---
source: https://docs.vmware.com/en/VMware-vSphere/6.5/com.vmware.vsphere.storage.doc/GUID-C06E2F04-C3F6-4701-B62E-BCECCEAA7045.html
---
# NFS File Locking

< 새 질문 만들기
마지막 업데이트 15 Sep 2016 0

File locking mechanisms are used to restrict access to data stored on a server to only one user or process at a time. NFS 3 and NFS 4.1 use incompatible file locking mechanisms.

NFS 3 locking on ESXi does not use the Network Lock Manager (NLM) protocol. Instead, VMware provides its own locking protocol. NFS 3 locks are implemented by creating lock files on the NFS server. Lock files are named .lck-file_id..

NFS 4.1 uses share reservations as a locking mechanism.

Because NFS 3 and NFS 4.1 clients do not use the same locking protocol, you cannot use different NFS versions to mount the same datastore on multiple hosts. Accessing the same virtual disks from two incompatible clients might result in incorrect behavior and cause data corruption.

**Parent topic:** [NFS Storage Guidelines and Requirements](https://docs.vmware.com/en/VMware-vSphere/6.5/com.vmware.vsphere.storage.doc/GUID-011DCC67-9876-4071-AED9-710D1E712E74.html)

## 관련 링크

- [NFS Security](https://docs.vmware.com/en/VMware-vSphere/6.5/com.vmware.vsphere.storage.doc/GUID-E8741AED-B66C-457E-A906-322746D79CCD.html)

- [NFS Storage Guidelines and Requirements](https://docs.vmware.com/en/VMware-vSphere/6.5/com.vmware.vsphere.storage.doc/GUID-011DCC67-9876-4071-AED9-710D1E712E74.html)
- [NFS Datastores](https://docs.vmware.com/en/VMware-vSphere/6.5/com.vmware.vsphere.storage.doc/GUID-32C31DA2-85F1-4417-B1CB-CFCD0F820453.html)

## 피드백



이 정보가 유용했나요?

- 예

- 아니요
