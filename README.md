<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>لعبة الفوازير</title>
    <style>
        body { font-family: sans-serif; text-align: center; padding: 50px; background-color: #f4f4f4; }
        .box { background: white; padding: 20px; border-radius: 10px; display: inline-block; }
        button { padding: 10px 20px; cursor: pointer; }
    </style>
</head>
<body>

<div class="box">
    <h2 id="question">اضغط للبدء</h2>
    <input type="text" id="answer" placeholder="اكتب إجابتك هنا">
    <button onclick="checkAnswer()">تأكد</button>
    <p id="result"></p>
</div>

<script>
    const questions = [
        {q: "ما هو المنتخب الذي فاز بأول كأس عالم؟", a: "الأوروغواي"},
        {q: "ما هي عاصمة مصر التاريخية قبل القاهرة؟", a: "الفسطاط"}
    ];
    let current = 0;
    document.getElementById("question").innerText = questions[current].q;

    function checkAnswer() {
        let userAns = document.getElementById("answer").value;
        if(userAns === questions[current].a) {
            document.getElementById("result").innerText = "إجابة صحيحة!";
            current++;
            if(current < questions.length) {
                document.getElementById("question").innerText = questions[current].q;
            } else {
                document.getElementById("question").innerText = "انتهت اللعبة!";
            }
        } else {
            document.getElementById("result").innerText = "حاول مرة أخرى";
        }
    }
</script>
</body>
</html>
