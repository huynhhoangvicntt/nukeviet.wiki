### 12/11/2024 Nâng cấp tính năng lưu trữ và hiển thị dữ liệu thống kê truy cập
Sửa cấu trúc bảng counter để lưu thêm thông tin ngày
```
ALTER TABLE `nv4_counter` ADD `stat_date` INT(11) NOT NULL DEFAULT '0' AFTER `last_update`;
```
```
ALTER TABLE `nv4_counter` ADD INDEX `stat_date` (`stat_date`);
```
```
ALTER TABLE `nv4_counter` DROP INDEX `c_type`;
ALTER TABLE `nv4_counter` ADD UNIQUE KEY `c_type_val_date` (`c_type`, `c_val`, `stat_date`);
```
Cập nhật file cài đặt
```
$db->query('INSERT INTO ' . $db_config['prefix'] . "_counter VALUES ('c_type', 'c_val', 0, 0, 0, 0, 0)");
```
Lưu ý:
Cần cập nhật tất cả các câu lệnh INSERT trong phần khởi tạo dữ liệu counter
Giá trị 0 ở cuối tương ứng với ngày hiện tại
Dữ liệu thống kê sẽ tự động lưu lại theo ngày khi hệ thống hoạt động