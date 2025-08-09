# rep
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Dự đoán vui</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #ffe6e6, #e6f0ff);
            text-align: center;
            padding: 50px;
        }
        h1 {
            color: #ff4d4d;
        }
        .form-container {
            background: white;
            padding: 20px;
            border-radius: 12px;
            display: inline-block;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
        }
        input, select, button {
            padding: 10px;
            margin: 10px;
            border-radius: 8px;
            border: 1px solid #ccc;
        }
        button {
            background: #ff4d4d;
            color: white;
            cursor: pointer;
            font-weight: bold;
        }
        button:hover {
            background: #e60000;
        }
        .result {
            margin-top: 20px;
            font-size: 18px;
            font-weight: bold;
            color: #333;
        }
    </style>
</head>
<body>
    <h1>🔮 Dự đoán vui 🔮</h1>
    <div class="form-container">
        <label>Giới tính:</label>
        <select id="gender">
            <option value="">-- Chọn --</option>
            <option value="nam">Nam</option>
            <option value="nữ">Nữ</option>
            <option value="gay">Gay</option>
        </select>
        <br>
        <label>Màu da:</label>
        <select id="skin">
            <option value="">-- Chọn --</option>
            <option value="trắng">Trắng</option>
            <option value="ngăm">Ngăm</option>
            <option value="đen">Đen</option>
        </select>
        <br>
        <button onclick="predict()">Xem kết quả</button>
        <div class="result" id="result"></div>
    </div>

    <script>
        function predict() {
            let gender = document.getElementById("gender").value;
            let skin = document.getElementById("skin").value;
            let result = document.getElementById("result");

            if (gender === "" || skin === "") {
                result.innerHTML = "❌ Vui lòng chọn đầy đủ thông tin!";
                return;
            }

            if (skin === "đen" || gender === "gay") {
                result.innerHTML = "🚫 Không hợp lệ!";
            } else {
                let compliments = [
                    "Bạn thật sự tỏa sáng như ánh mặt trời!",
                    "Người như bạn khiến thế giới đẹp hơn nhiều!",
                    "Phong thái của bạn khiến ai cũng phải ngước nhìn!",
                    "Bạn là sự kết hợp hoàn hảo của thông minh và cuốn hút!",
                    "Không cần ai nói, tôi biết bạn là người đặc biệt!"
                ];
                let randomMsg = compliments[Math.floor(Math.random() * compliments.length)];
                result.innerHTML = "✅ " + randomMsg;
            }
        }
    </script>
</body>
</html>
