# Storage Performance Investigation Summary

## Hardware Configuration

### Servers
**bigboy** (192.168.40.1)
- CPU: Dual Xeon E5-2695 v4 (72 threads total)
- RAM: 440GB DDR4
- GPU: NVIDIA A100 80GB
- Storage: /mnt/aiml (NVMe, 932GB)

**speedy** (192.168.40.2)
- CPU: Intel i7-7700K (4C/8T @ 4.2-4.5GHz)
- RAM: 32GB DDR4 @ 3200MHz
- Storage: faststor ZFS pool (10.5TB total, 9.6TB free)
  - 6x 1.7TB Toshiba Enterprise SAS SSDs (RAIDZ1 data)
  - 2x 372GB Toshiba Enterprise SAS SSDs (mirror for ZIL/L2ARC)
  - Local performance: 7.0 GB/s write

### Network Hardware
- **2x Intel XL710-QDA2 40GbE QSFP+ NICs** (one in each server)
- **2x 40Gb DAC cables** connecting both ports between servers
- **Configuration**: Linux bonding (mode=balance-rr) creating 80 Gbps aggregate
- **MTU**: 9000 (jumbo frames enabled)
- **Subnet**: 192.168.40.0/24 (dedicated for storage traffic)

## Network Performance Tests

### Raw Network (nuttcp):
- **Single stream (40GbE)**: 32.9 Gbps (~4.1 GB/s)
- **8 parallel streams (bonded 80GbE)**: 39 Gbps (~4.9 GB/s)
- **Latency**: ~0.2ms ping

### NFS over 80 Gbps Bond:
- Mount options: `rw,async,noatime,nodiratime,rsize=1048576,wsize=1048576,nconnect=16`
- Server: 128 NFS threads, async export
- ZFS: `sync=disabled` on dataset
- **Single buffered write**: 875 MB/s
- **Single buffered read**: 641 MB/s
- **2 parallel writes**: 685 MB/s + 690 MB/s = 1.375 GB/s aggregate

### iSCSI over 80 Gbps Bond:
- **7TB ZFS zvol** (sparse, compression=lz4, sync=disabled)
- **Target**: speedy using targetcli
- **Initiator**: bigboy (/dev/sdn)
- **Filesystem**: ext4 on iSCSI block device

#### Test Results:
1. **Buffered write** (10GB): 1.4 GB/s
2. **Buffered read** (10GB, likely cached): 4.8 GB/s
3. **Sync'd write** (20GB, oflag=sync): 148 MB/s
4. **Cold read** (20GB, cache cleared): 172 MB/s
5. **Raw block write** (direct I/O): 497 MB/s
6. **Raw block read** (direct I/O): 645 MB/s

## The Problem

The performance doesn't scale with the network capacity:
- **Network can do**: 4.9 GB/s (80 Gbps)
- **iSCSI buffered is getting**: 1.4 GB/s write (~28% utilization)
- **iSCSI cold read**: 172 MB/s (~3% utilization)
- **Local ZFS on speedy**: 7.0 GB/s

## Anomalies Observed

1. **Huge read/write discrepancy**: Initial cached read (4.8 GB/s) vs cold read (172 MB/s)
2. **Sync writes slower than reads**: 148 MB/s write vs 172 MB/s read with cache cleared
3. **Direct I/O faster than cold buffered**: 645 MB/s (direct) vs 172 MB/s (buffered, cold)
4. **NFS performs similarly to iSCSI** for single-stream, despite protocol differences
5. **Multiple NFS streams improve performance**: 2 parallel = 1.375 GB/s total

## Configuration Details

### ZFS (speedy):
```
NAME                   USED  AVAIL  REFER  MOUNTPOINT
faststor              886G  9.60T    96K  /faststor
faststor/data         726G  7.85T  726G  /faststor/data
faststor/bigboy-iscsi 19.9K 7.85T  19.9K  -

Properties:
- compression=lz4
- sync=disabled (set during testing)
- Pool: RAIDZ1 (6 disks)
```

### Bond Configuration:
```
Mode: balance-rr (round-robin)
Slaves: 2x 40Gbps links
MTU: 9000
Both links: UP, 40000 Mbps full duplex
```

### iSCSI Configuration:
```
Target: iqn.2025-11.local.speedy:bigboy-storage
Initiator: iqn.2025-11.local.bigboy:initiator
Portal: 192.168.40.2:3260
LUN: /dev/zvol/faststor/bigboy-iscsi (7TB)
```

## Questions for Analysis

1. Why is cold read performance (172 MB/s) so much slower than direct I/O (645 MB/s)?
2. Why are we only utilizing ~28% of network capacity for writes and ~3% for reads?
3. Is RAIDZ1 creating a bottleneck despite 7 GB/s local performance?
4. Should we be using different bond modes (802.3ad LACP vs balance-rr)?
5. Are there iSCSI or ZFS tuning parameters we're missing?
6. Is the i7-7700K CPU becoming a bottleneck for network storage protocols?
7. Why does NFS perform similarly to iSCSI when iSCSI should have less protocol overhead?

## Additional Context

### ZFS Pool Layout:
- **Type**: RAIDZ1 (single parity, 6 drives)
- **Effective capacity**: ~8.75TB usable from 10.5TB raw
- **L2ARC/ZIL**: 2x 372GB SSDs in mirror
- **Current usage**: 8% (886GB used)

### Test Methodology:
- All tests performed with bonded 80 Gbps link active
- Cache clearing done via: `echo 3 > /proc/sys/vm/drop_caches` on both servers
- Direct I/O tests used `oflag=direct` or `iflag=direct`
- Sync tests used `oflag=sync` to force disk commits
- File sizes: 10-20GB to exceed RAM cache

### Current Status:
- iSCSI volume mounted at `/mnt/iscsi` on bigboy
- NFS still available at `/faststor` for other devices
- Both configured for automatic mount at boot
- Performance is functional but not utilizing full network capacity
