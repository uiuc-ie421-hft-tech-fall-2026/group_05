# Running with Vagrant

Use the [Vagrantfile](Vagrantfile) to test the OMS in an Ubuntu VM, or to run the exchange and each Raft node on its own VM.

> **Verification status** (2026-12-04): Sections 0–6 were run end to end on an Apple Silicon Mac with Vagrant 2.4.9, VirtualBox 7.2.6, and `bento/ubuntu-24.04` (202510.26.0), with 3 nodes. `make test` passed in full inside the Linux (arm64) VM, and the expected outputs annotated in Sections 3–5 match the actual results. **Not yet tested**: the destroy-and-rebuild steps in Sections 7 and 8, node counts other than 3, and Parallels.

## 0. Prerequisites

You need Vagrant and a hypervisor (VirtualBox by default). To install Vagrant on macOS:

```bash
brew install --cask vagrant
```

Confirm that both are installed:

```bash
vagrant --version
```

```bash
VBoxManage --version
```

The installer is about 56 MB and will ask for your computer password. Run all `vagrant` commands from the repository root (the directory containing `Vagrantfile`). The first boot downloads the `bento/ubuntu-24.04` box (about 767 MB), and each VM then installs a compiler and builds the project, so expect to wait a few minutes.

Each VM gets 2 CPU cores and 1536 MB of memory by default:

| Scenario | VMs | Approx. memory |
|---|---|---|
| Run tests on a single VM | 1 | 1.5 GB |
| 3-node cluster | 4 | 6 GB |
| 5-node cluster | 6 | 9 GB |
| 10-node cluster | 11 | 16.5 GB |

## 1. Run the tests on Linux

Boot and build:

```bash
vagrant up test
```

Run the full test suite:

```bash
vagrant ssh test -c "make -C /vagrant test"
```

Shut it down afterwards to free memory:

```bash
vagrant halt test
```

## 2. Start a three-node cluster

```bash
vagrant up exchange alpha bravo charlie
```

| VM | IP | Runs | Ports |
|---|---|---|---|
| `exchange` | 192.168.56.10 | Simulated exchange | 27101 |
| `alpha` | 192.168.56.11 | OMS node | Client 27111, Raft 27211 |
| `bravo` | 192.168.56.12 | OMS node | Same as above |
| `charlie` | 192.168.56.13 | OMS node | Same as above |

Each process runs as a system service named `oms` that starts on boot and restarts automatically if it crashes.

Check the VM status:

```bash
vagrant status
```

SSH into the `exchange` VM. All of the OMS commands below are run from here:

```bash
vagrant ssh exchange
```

Inside the VM, define a few shorthands:

```bash
oms=/vagrant/build/oms
exchange=192.168.56.10:27101
show() { for ip in 11 12 13; do printf '.%s  ' "$ip"; timeout 2 $oms rpc 192.168.56.$ip:27111 STATUS || echo '(no response)'; done; }
```

Check each node's role:

```bash
show
```

The output format is `OK RAFT <role> <term> <leader name> <commit index> <last log index>`. Find the node whose role is `LEADER` and save its address (alpha is assumed below):

```bash
leader=192.168.56.11:27111
```

## 3. Demo: placing an order and a partial fill

Run the following commands in the `exchange` VM.

```bash
$oms rpc "$leader" READY                                        # expected: OK READY
$oms rpc "$leader" SUBMIT demo-new ordinary 10 ES BUY 100       # expected: OK ordinary OPEN 0 10 1
$oms rpc "$exchange" FILL demo-fill ordinary 4
$oms rpc "$leader" RECONCILE
$oms rpc "$leader" GET ordinary                                 # expected: OK ordinary PARTIAL 4 10 2
$oms rpc "$leader" RISK ES                                      # expected: OK RISK ES 4 6 0 10
```

This places a buy order for 10 contracts, of which the exchange fills 4. The last line reads: net filled 4, open buy quantity 6, open sell quantity 0, risk limit used 10.

## 4. Demo: recovering after the leader crashes

Make the exchange accept the next order without replying. In the `exchange` VM, run:

```bash
$oms rpc "$exchange" DROP_NEXT SUBMIT
$oms rpc "$leader" SUBMIT demo-loss orphan 10 NQ BUY 100        # expected: ERR UNAVAILABLE
$oms rpc "$exchange" GET orphan                                 # expected: OK orphan OPEN 0 10 1
```

**In a separate Mac terminal**, force the leader VM off to simulate a machine crash (replace with the actual leader's name):

```bash
vagrant halt -f alpha
```

Back in the `exchange` VM, have the exchange fill 4 contracts of the order, then find the new leader. The powered-off node will show `(no response)` after 2 seconds.

```bash
$oms rpc "$exchange" FILL demo-orphan-fill orphan 4
show
```

Save the `LEADER` with the higher term (bravo is assumed below):

```bash
replacement=192.168.56.12:27111
```

Check that the new leader has recovered the order:

```bash
$oms rpc "$replacement" READY                                   # expected: OK READY
$oms rpc "$replacement" GET orphan                              # expected: OK orphan PARTIAL 4 10 2
$oms rpc "$replacement" RISK NQ                                 # expected: OK RISK NQ 4 6 0 10
$oms rpc "$replacement" SUBMIT demo-resume fresh 1 NQ SELL 100  # expected: OK fresh OPEN 0 1 1
```

In the Mac terminal, bring the crashed VM back up:

```bash
vagrant up alpha
```

Back in the `exchange` VM, wait for it to catch up on the log. You may need to retry a few times.

```bash
$oms rpc 192.168.56.11:27111 INSPECT orphan                     # expected: OK orphan PARTIAL 4 10 2
```

## 5. Advanced: network partition

This section cuts the leader off from the other two nodes while it can still reach the exchange.

First, in the `exchange` VM, use `show` to find the current leader, save it as `old`, and have it pass a readiness check. Bravo is assumed below; **adjust to your actual result**:

```bash
show
```

```bash
old=192.168.56.12:27111
$oms rpc "$old" READY                                           # expected: OK READY
```

In the Mac terminal, cut it off from the other two nodes. If the leader is not bravo, change the VM name and replace the two IPs with those of the other two nodes:

```bash
vagrant ssh bravo -c "sudo iptables -I INPUT -s 192.168.56.11 -j DROP; sudo iptables -I INPUT -s 192.168.56.13 -j DROP"
```

Wait a few seconds, then check from the `exchange` VM. The other two nodes will elect a new leader with a higher term; the old leader still shows `LEADER`, but with a lower term:

```bash
show
```

Save the new leader as `new`. Alpha is assumed below; **adjust to your actual result**. A wrong address returns `ERR NOT_LEADER <node name>`:

```bash
new=192.168.56.11:27111
```

The old leader cannot get a majority to acknowledge, so both reads and writes fail and no orders are sent to the exchange. The new leader works normally.

```bash
$oms rpc "$old" GET ordinary                                    # expected: ERR RAFT_NO_QUORUM
$oms rpc "$old" SUBMIT demo-isolated isolated 1 NQ BUY 100      # expected: ERR RAFT_NO_QUORUM
$oms rpc "$exchange" GET isolated                               # expected: ERR UNKNOWN_ORDER
$oms rpc "$new" READY                                           # expected: OK READY
$oms rpc "$new" SUBMIT demo-quorum quorum 1 NQ BUY 100          # expected: OK quorum OPEN 0 1 1
```

In the Mac terminal, restore the network (this flushes all INPUT rules on that VM; a freshly created VM has none by default):

```bash
vagrant ssh bravo -c "sudo iptables -F INPUT"
```

Back in the `exchange` VM: the old leader steps down to `FOLLOWER`, picks up the new order, and does not keep the order that was rejected during the partition:

```bash
show
$oms rpc "$old" INSPECT quorum                                  # expected: OK quorum OPEN 0 1 1
$oms rpc "$old" INSPECT isolated                                # expected: ERR UNKNOWN_ORDER
```

## 6. After changing the code

Copy the new code into the VMs:

```bash
vagrant rsync exchange alpha bravo charlie
```

Rebuild and restart the services:

```bash
vagrant provision exchange alpha bravo charlie
```

## 7. Rerunning the demo or changing the node count

Order IDs and request IDs are persisted in the WAL. To rerun the demo from scratch, destroy the cluster and rebuild it. **Destroy the exchange together with the nodes**: if you destroy only the nodes, the exchange still remembers the old term and will reject requests from the new cluster.

```bash
vagrant destroy -f exchange alpha bravo charlie
```

To switch to 5 nodes, first destroy the old cluster as above, then set the node count in the same terminal. Every subsequent `vagrant` command must run with this value set.

```bash
export OMS_NODES=5
```

```bash
vagrant up exchange alpha bravo charlie delta echo
```

`delta` and `echo` get IPs .14 and .15. Change `for ip in 11 12 13` in `show` to `11 12 13 14 15`. Nodes are named alpha, bravo, charlie, delta, echo, foxtrot, golf, hotel, india, juliett, in that order, up to a maximum of 10.

## 8. Stopping and deleting

Shut down and keep the data:

```bash
vagrant halt
```

Delete the VMs and their data:

```bash
vagrant destroy -f
```

If you set `OMS_NODES`, keep the same value when destroying; otherwise the extra nodes will not be deleted.

## Configuration

| Environment variable | Meaning | Default |
|---|---|---|
| `OMS_NODES` | Number of OMS nodes, 3 to 10 | 3 |
| `OMS_MEMORY` | Memory per VM (MB) | 1536 |
| `OMS_BOX` | Vagrant box | `bento/ubuntu-24.04` |

## Troubleshooting

Check whether the service is running:

```bash
vagrant ssh alpha -c "systemctl status oms --no-pager"
```

View the service logs:

```bash
vagrant ssh alpha -c "journalctl -u oms -n 50 --no-pager"
```

| Symptom | Things to try |
|---|---|
| The file copy (rsync) step fails | The rsync bundled with macOS worked in testing; if your version doesn't, install a newer one with `brew install rsync` |
| Not enough memory | Reduce the node count, or set `export OMS_MEMORY=1024` |
| You want to use Parallels | Run `vagrant plugin install vagrant-parallels` first, then add `--provider=parallels` when booting; requires the Pro or Business edition |
