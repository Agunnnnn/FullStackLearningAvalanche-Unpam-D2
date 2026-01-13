# Avalanche Short Course
# TUGAS YANG SAYA KERJAKAN

##3.1 Task 1 – Ownership
Pastikan contract memiliki:
-owner
-Event OwnerSet

##3.2 Task 2 – Event Validation
Pastikan:
-OwnerSet muncul saat deploy
-ValueUpdated muncul saat set value

##3.3 Task 3 – Deploy Ulang
Compile ulang
Deploy ulang ke Fuji
Simpan:
-Contract address
-ABI JSON

##Task 4 – (Optional / Advanced) Access Control
menggunakan

modifier onlyOwner() {
    require(msg.sender == owner, "Not owner");
    _;
}
