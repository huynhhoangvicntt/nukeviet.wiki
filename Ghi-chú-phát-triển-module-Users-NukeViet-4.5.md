### 30/10/2024 Thêm bảng matrix và cập nhật field_type trong bảng field
Tạo bảng matrix để lưu thông tin ma trận
```
CREATE TABLE IF NOT EXISTS `nv4_users_matrix` (
    `fid` mediumint(8) NOT NULL,
    `rows_matrix` smallint(4) NOT NULL DEFAULT '0',
    `cols_matrix` smallint(4) NOT NULL DEFAULT '0',
    `row_title` text,
    `col_title` text,
    PRIMARY KEY (`fid`)
) ENGINE=MyISAM;
```
Cập nhật trường field_type trong bảng field để thêm kiểu matrix
```
ALTER TABLE `nv4_users_field` MODIFY COLUMN `field_type` enum('number','date','textbox','textarea','editor','select','radio','checkbox','multiselect','matrix') NOT NULL DEFAULT 'textbox';
```