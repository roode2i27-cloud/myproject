<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kawaii Translator | مترجمي اللطيف</title>
    
    <style>
        /* تنسيق الألوان: أسود وبيبي بنك */
        body {
            background-color: #121212; /* أسود غامق */
            color: #ffb6c1; /* بيبي بنك */
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            overflow-x: hidden;
        }

        .container {
            background-color: #1e1e1e;
            width: 90%;
            max-width: 500px;
            padding: 30px;
            border-radius: 30px;
            border: 2px solid #ffb6c1;
            box-shadow: 0 0 20px rgba(255, 182, 193, 0.3);
            text-align: center;
            position: relative;
        }

        .anime-img {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            border: 4px solid #ffb6c1;
            margin-bottom: 20px;
            object-fit: cover;
            box-shadow: 0 0 15px #ffb6c1;
        }

        h1 {
            font-size: 1.8rem;
            margin-bottom: 20px;
            text-shadow: 2px 2px #000;
        }

        textarea {
            width: 100%;
            height: 100px;
            background: #2a2a2a;
            border: 1.5px solid #ffb6c1;
            border-radius: 15px;
            color: white;
            padding: 15px;
            box-sizing: border-box;
            font-size: 1rem;
            text-align: center;
            outline: none;
            resize: none;
        }

        textarea::placeholder {
            color: #888;
        }

        button {
            background-color: #ffb6c1;
            color: #121212;
            border: none;
            padding: 12px 30px;
            border-radius: 50px;
            font-weight: bold;
            font-size: 1.1rem;
            cursor: pointer;
            margin-top: 20px;
            transition: 0.3s ease;
        }

        button:hover {
            transform: scale(1.1);
            background-color: #ff8da1;
            box-shadow: 0 0 15px #ffb6c1;
        }

        .result-box {
            margin-top: 25px;
            padding: 20px;
            background: #2a2a2a;
            border-radius: 15px;
            min-height: 50px;
            border-left: 5px solid #ffb6c1;
            color: #fff;
            font-size: 1.2rem;
            display: none; /* يظهر فقط عند الترجمة */
        }

        .footer-anime {
            position: absolute;
            bottom: -50px;
            right: -20px;
            width: 100px;
        }
    </style>
</head>
<body>

    <div class="container">
       
        <h1>مترجم </h1>

        <textarea id="sourceText" placeholder="اكتبي الكلمة أو الجملة هنا (English)..."></textarea>

        <button onclick="startTranslation()">ترجمي الآن 🎀</button>

        <div id="result" class="result-box"></div>

    
    </div>

    <script>
        
        const dictionary = {
            "hello": "مرحباً يا جميلة",
            "baby you got this": "انتي قدها",
            "art": "فن",
            "the project": " مشروع المهارات الرقميه",
            "قمر": "moon",
            "dream": "حلم",
            "جبال": "mountains",
            "my world": "عالمي", 
            "sad": "حزين",
            "صباح الخير": "good morning",
            "u can tell me " : " تقدر تقول لي",
            "how are you": "  كيفك ",
            "good morning": "صباح الجمال"

        };
        function startTranslation() {
            const input = document.getElementById('sourceText').value.toLowerCase().trim();
            const resultDiv = document.getElementById('result');

            if (input === "") {
                resultDiv.style.display = "block";
                resultDiv.innerText = "اكتبي شيئاً أولاً  ! ";
                return;
            }

            // محرك الترجمة: يبحث عن جملة كاملة أو يترجم كلمة كلمة
            let translation = "";

            if (dictionary[input]) {
                // إذا وجد الجملة كاملة في القاموس
                translation = dictionary[input];
            } else {
                // إذا لم يجدها، يحاول ترجمة كل كلمة 
                let words = input.split(" ");
                let translatedArray = words.map(word => dictionary[word] || word);
                translation = translatedArray.join(" ");
            }

            // عرض النتيجة بحركة لطيفة
            resultDiv.style.display = "block";
            resultDiv.innerText = translation;
            
            // إضافة تنبيه بسيط إذا كانت الكلمة غير موجودة
            if (translation === input) {
             resultDiv.innerText="لم اجد هده الكلمه بعد"  
            }
        }
    </script>

</body>
</html>
