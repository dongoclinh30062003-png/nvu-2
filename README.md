<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Lịch hoạt động CLB Thể thao</title>
    <style>
        table {
            border-collapse: collapse; /* Giúp đường viền mảnh và gọn hơn */
            width: 100%;
        }
        th, td {
            border: 1px solid black;
            padding: 8px;
            text-align: center;
        }
    </style>
</head>
<body>

    <table border="1">
        <caption><b>Lịch hoạt động CLB Thể thao</b></caption>
        
        <!-- Hàng 1: Tiêu đề chính -->
        <tr>
            <th rowspan="2">Bộ môn</th>
            <th rowspan="2">GV phụ trách</th>
            <th colspan="5">Ngày</th>
        </tr>
        
        <!-- Hàng 2: Các ngày trong tuần -->
        <tr>
            <th>Thứ 2</th>
            <th>Thứ 3</th>
            <th>Thứ 4</th>
            <th>Thứ 5</th>
            <th>Thứ 6</th>
        </tr>
        
        <!-- Hàng 3: Bóng đá -->
        <tr>
            <td>Bóng đá</td>
            <td>Thầy Khải</td>
            <td></td>
            <td>X</td>
            <td></td>
            <td></td>
            <td>X</td>
        </tr>
        
        <!-- Hàng 4: Bóng chuyền -->
        <tr>
            <td>Bóng chuyền</td>
            <td>Cô Lan</td>
            <td>X</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        
        <!-- Hàng 5: Bóng rổ -->
        <tr>
            <td>Bóng rổ</td>
            <td>Thầy Vũ</td>
            <td></td>
            <td></td>
            <td>X</td>
            <td></td>
            <td></td>
        </tr>
        
        <!-- Hàng 6: Võ thuật (gồm 3 phân môn nhỏ) -->
        <tr>
            <td rowspan="3">Võ thuật</td>
            <td>Thầy Hoàng - Karatedo</td>
            <td>X</td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>Thầy Đức - Taekwondo</td>
            <td></td>
            <td>X</td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>Thầy Thành - Vovinam</td>
            <td></td>
            <td></td>
            <td>X</td>
            <td></td>
            <td></td>
        </tr>
        
        <!-- Hàng 7: Bơi -->
        <tr>
            <td>Bơi</td>
            <td>Cô Bích</td>
            <td></td>
            <td></td>
            <td>X</td>
            <td></td>
            <td>X</td>
        </tr>
    </table>

</body>
</html>
