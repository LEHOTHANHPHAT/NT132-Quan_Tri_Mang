=== 1. CAU HINH EXPORT ===
/exports            192.168.10.0/24(ro,sync,fsid=0,crossmnt,no_subtree_check)
/exports/share      192.168.10.101(rw,sync,fsid=1,no_subtree_check,root_squash) 192.168.10.0/24(ro,sync,fsid=1,no_subtree_check,root_squash)
/exports/no_squash  192.168.10.0/24(rw,sync,fsid=2,no_subtree_check,no_root_squash)

=== 2. KET QUA EXPORTFS -V TREN NODE 1 ===
/exports/share	192.168.10.101(sync,wdelay,hide,no_subtree_check,fsid=1,sec=sys,rw,secure,root_squash,no_all_squash)
/exports      	192.168.10.0/24(sync,wdelay,hide,crossmnt,no_subtree_check,fsid=0,sec=sys,ro,secure,root_squash,no_all_squash)
/exports/share	192.168.10.0/24(sync,wdelay,hide,no_subtree_check,fsid=1,sec=sys,ro,secure,root_squash,no_all_squash)
/exports/no_squash
		192.168.10.0/24(sync,wdelay,hide,no_subtree_check,fsid=2,sec=sys,rw,secure,no_root_squash,no_all_squash)

=== 3. TEST CLIENT 1 (192.168.10.101 - RW) ===
-rw-r--r-- 1 nobody nogroup 29 Nov  8 10:23 /mnt/nfs_share/minhchung.txt

=== 4. TEST CLIENT 2 (192.168.10.102 - RO) ===
Thanh Phat xac nhan ghi file
--> Thu xoa file tren Client 2:
rm: cannot remove '/mnt/nfs_share/minhchung.txt': Read-only file system

=== 5. MINH CHUNG NODE 2 HOAT DONG (.12) ===
/exports/share  192.168.10.101(sync,wdelay,hide,no_subtree_check,fsid=1,sec=sys,rw,secure,root_squash,no_all_squash)
/exports        192.168.10.0/24(sync,wdelay,hide,crossmnt,no_subtree_check,fsid=0,sec=sys,ro,secure,root_squash,no_all_squash)
/exports/share  192.168.10.0/24(sync,wdelay,hide,no_subtree_check,fsid=1,sec=sys,ro,secure,root_squash,no_all_squash)
/exports/no_squash
                192.168.10.0/24(sync,wdelay,hide,no_subtree_check,fsid=2,sec=sys,rw,secure,no_root_squash,no_all_squash)
=== 6. KET QUA MOUNT SANG NODE 2 TU CLIENT 1 ===

# Gắn /share vào Client 1 (192.168.10.101) và Client 2 (192.168.10.102):
  - docker exec nfs-client-1 bash -c "mkdir -p /mnt/nfs_share && (mountpoint -q /mnt/nfs_share || mount -t nfs4 -o vers=4.1,proto=tcp 192.168.10.11:/share /mnt/nfs_share)"

  - docker exec nfs-client-2 bash -c "mkdir -p /mnt/nfs_share && (mountpoint -q /mnt/nfs_share || mount -t nfs4 -o vers=4.1,proto=tcp 192.168.10.11:/share /mnt/nfs_share)"
# Client 1 tạo và sửa file
- docker exec -it nfs-client-1 bash // Vào container Client 1
- cd mnt/nfs_share/
- echo 'Dong 1: Demo Client 1 tao File' > demo_kb1.txt
- echo 'Dong 2: Demo Client 1 sua File' >>demo_kb1.txt

# Client 2 đọc file do Client 1 tạo
- docker exec -it nfs-client-2 bash // Vào container Client 2
- cd mnt/nfs_share/
- cat demo_kb1.txt

# Client 2 thử ghi vào một file kiểm thử riêng và xóa file 
- echo 'Client 2 sua File' >> demo_kb1.txt 
- rm demo_kb1.txt
