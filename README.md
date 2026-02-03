<?php
require_once 'connectdb.php'; 
if ($_SERVER['REQUEST_METHOD'] == 'POST' && !empty($_POST['mat_id'])) {
    $edit_id = mysqli_real_escape_string($conn, $_POST['mat_id']);
    $mat_name = mysqli_real_escape_string($conn, $_POST['mat_name']);
    $category_id  = mysqli_real_escape_string($conn, $_POST['category_id ']);
    $quantity = mysqli_real_escape_string($conn, $_POST['quantity']);
    $unit = mysqli_real_escape_string($conn, $_POST['unit']);
    $min_stock = mysqli_real_escape_string($conn, $_POST['min_stock']);
    $max_stock = mysqli_real_escape_string($conn, $_POST['max_stock']);
    $status = mysqli_real_escape_string($conn, $_POST['status']);
    
    // คำสั่ง SQL สำหรับอัปเดตข้อมูลผู้ใช้
    $sql_update = "UPDATE build_mater_equip SET mat_name='$mat_name', category_id='$category_id', quantity='$quantity', unit='$unit', min_stock='$min_stock', max_stock='$max_stock', status='$status' WHERE mat_id='$edit_id'";
   
    if (mysqli_query($conn, $sql_update)) {
        echo "<script>alert('อัปเดตข้อมูลสำเร็จ');</script>";
        echo "<script>window.location.href='user_report.php';</script>";
        exit();
    } else {
        echo "Error updating record: " . mysqli_error($conn);
    }
}
if ($_SERVER['REQUEST_METHOD'] == 'GET' && !empty($_GET['edit_id'])) {
    // echo $_GET['edit_id'];
    $edit_id = mysqli_real_escape_string($conn, $_GET['edit_id']);
    // ดึงข้อมูล
    $sql_edit = "SELECT * FROM build_mater_equip WHERE mat_id = '$edit_id'";
    $result_edit = mysqli_query($conn, $sql_edit);
    $equip_data = mysqli_fetch_assoc($result_edit);
}
?>
