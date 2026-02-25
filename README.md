<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>لعبة حارس التراث - نعيش المشهد، ونبني القصة</title>
    <style>
        :root {
            --primary-color: #006C35; /* أخضر سعودي */
            --secondary-color: #D4AF37; /* ذهبي */
            --bg-color: #F4F1EA; /* لون ورقي قديم */
            --text-color: #333;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }
        .game-container {
            background-color: white;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            width: 90%;
            max-width: 600px;
            padding: 30px;
            text-align: center;
            border-top: 5px solid var(--primary-color);
        }
        h1 {
            color: var(--primary-color);
            font-size: 24px;
            margin-bottom: 5px;
        }
        .subtitle {
            color: #666;
            font-size: 14px;
            margin-bottom: 20px;
        }
        .progress-bar {
            background-color: #e0e0e0;
            height: 10px;
            border-radius: 5px;
            margin-bottom: 20px;
            overflow: hidden;
        }
        .progress {
            background-color: var(--secondary-color);
            height: 100%;
            width: 0%;
            transition: width 0.3s ease;
        }
        .scenario-text {
            font-size: 18px;
            line-height: 1.6;
            margin-bottom: 30px;
            font-weight: bold;
        }
        .options {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }
        .option-btn {
            background-color: #fff;
            border: 2px solid var(--primary-color);
            color: var(--primary-color);
            padding: 15px;
            border-radius: 8px;
            font-size: 16px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-family: inherit;
        }
        .option-btn:hover {
            background-color: var(--primary-color);
            color: white;
        }
        .feedback {
            margin-top: 20px;
            font-size: 16px;
            font-weight: bold;
            min-height: 25px;
        }
        .score-display {
            margin-top: 20px;
            font-size: 14px;
            color: #888;
        }
        .hidden {
            display: none;
        }
    </style>
</head>
<body>

    <div class="game-container">
        <h1>رحلة في زمن التأسيس</h1>
        <div class="subtitle">نعيش المشهد، ونبني القصة - ابتكار تقني لحماية التراث</div>
        
        <div id="game-screen">
            <div class="progress-bar"><div class="progress" id="progress"></div></div>
            <div class="scenario-text" id="scenario-text">مرحباً بك يا حارس التراث! هل أنت مستعد للرحلة؟</div>
            
            <div class="options" id="options-container">
                <button class="option-btn" onclick="startGame()">ابدأ الرحلة الآن</button>
            </div>
            
            <div class="feedback" id="feedback"></div>
            <div class="score-display">النقاط: <span id="score">0</span> / 100</div>
        </div>

        <div id="result-screen" class="hidden">
            <h2 id="final-title">انتهت الرحلة!</h2>
            <p id="final-message" class="scenario-text"></p>
            <button class="option-btn" onclick="location.reload()">إعادة الرحلة</button>
        </div>
    </div>

    <script>
        const scenarios = [
            {
                question: "الموقف 1: يقابل فريقك وفداً لزيارة الدرعية، كيف ترحب بهم لتعزيز الهوية الوطنية؟",
                options: [
                    { text: "أقدم لهم القهوة السعودية الأصيلة كرمز للجود والكرم.", isCorrect: true, reply: "أحسنت! القهوة السعودية رمز أصيل للضيافة وثقافة راسخة." },
                    { text: "أقدم لهم مشروبات عصرية مستوردة.", isCorrect: false, reply: "الضيافة التقليدية تعكس هويتنا وتاريخنا، حاول التركيز على التراث!" }
                ]
            },
            {
                question: "الموقف 2: طلب منك المساعدة في ترميم قصر طيني تاريخي، ماذا تختار؟",
                options: [
                    { text: "استخدام الأسمنت الحديث لإنجاز العمل بسرعة.", isCorrect: false, reply: "الأسمنت يشوه التراث! يجب الحفاظ على أصالة المكان." },
                    { text: "الترميم بالمواد الأصلية (الطين والتبن) مع توثيق المبنى بنموذج ثلاثي الأبعاد 3D.", isCorrect: true, reply: "رائع! دمجت بين أصالة الماضي وتقنية التوثيق الرقمي الحديثة." }
                ]
            },
            {
                question: "الموقف 3: تجهز لعرض أزياء يوم التأسيس، كيف تحفظ هذه الأزياء للأجيال القادمة؟",
                options: [
                    { text: "أقوم بعمل مسح رقمي (3D Scan) لنقوش 'المرودن' و'النشل' لإنشاء أرشيف رقمي.", isCorrect: true, reply: "ابتكار مذهل! التقنية تحفظ تراثنا المادي من الاندثار." },
                    { text: "أكتفي بالتقاط صورة سريعة بالهاتف.", isCorrect: false, reply: "الصور جيدة، لكن المسح الرقمي يحفظ التفاصيل والنقوش بدقة أعلى!" }
                ]
            },
            {
                question: "الموقف 4: جدك المسن يروي قصة عن تلاحم المجتمع في زمن التأسيس..",
                options: [
                    { text: "أستخدم تطبيق 'تحويل الصوت إلى نص' لتوثيق القصة وإضافتها لمكتبة المدرسة.", isCorrect: true, reply: "تفكير سليم! التوثيق الشفوي باستخدام الذكاء الاصطناعي يحفظ التاريخ." },
                    { text: "أستمع للقصة فقط دون تدوينها.", isCorrect: false, reply: "القصص غير الموثقة قد تُنسى مع الزمن، التوثيق مهم." }
                ]
            },
            {
                question: "الموقف 5: طُلب منك تصميم راية التأسيس لاحتفال المدرسة..",
                options: [
                    { text: "أرسم أي علم أخضر عشوائي.", isCorrect: false, reply: "دقة المعلومات التاريخية مهمة، راية التأسيس لها تصميم محدد!" },
                    { text: "أبحث في قواعد البيانات التاريخية عن تصميم الراية الأصلي وأطبعه بتقنية 3D.", isCorrect: true, reply: "إجابة دقيقة! البحث العلمي والتقنية يعززان دقة نقل التاريخ." }
                ]
            },
            {
                question: "الموقف 6: تزور حرفية تصنع 'السدو' التقليدي..",
                options: [
                    { text: "أتعلم نقوش السدو الهندسية وأبرمجها كواجهة مستخدم (UI) لموقع المدرسة.", isCorrect: true, reply: "إبداع حقيقي! إحياء الفنون التقليدية في التصاميم التقنية الحديثة." },
                    { text: "أشتري قطعة صغيرة وأغادر.", isCorrect: false, reply: "يمكنك استلهام التراث لصنع ابتكارات حديثة بدلاً من مجرد الشراء." }
                ]
            },
            {
                question: "الموقف 7: اكتشفت أهمية 'الخيل العربية الأصيلة' في توحيد البلاد..",
                options: [
                    { text: "أكتفي بقراءة كتاب عن الخيل.", isCorrect: false, reply: "القراءة مفيدة، لكن المسابقة تتطلب ابتكاراً تقنياً لحماية التراث!" },
                    { text: "أصمم قاعدة بيانات رقمية (Database) لحفظ أنساب الخيل لحمايتها من التزوير.", isCorrect: true, reply: "ممتاز! استخدمت التقنية كدرع لحماية الموروث الوطني." }
                ]
            },
            {
                question: "الموقف 8: في سوق 'المقيبرة' التاريخي، كيف تطبق قيم التجارة القديمة اليوم؟",
                options: [
                    { text: "أصمم تطبيق 'مقايضة ذكي' لطلاب المدرسة يعتمد على الأمانة التي امتاز بها الأجداد.", isCorrect: true, reply: "فكرة عبقرية! نقلت القيم الأخلاقية العظيمة إلى قالب تقني معاصر." },
                    { text: "أفضل عدم التدخل في التجارة.", isCorrect: false, reply: "التجارة جزء من تاريخنا، يجب الاستفادة من قيمها القديمة." }
                ]
            },
            {
                question: "الموقف 9: لزراعة ساحة المدرسة، ماذا تستلهم من التراث؟",
                options: [
                    { text: "أزرع 'النخلة' رمز العطاء، وأربطها بنظام ري ذكي (IoT) لتوفير المياه.", isCorrect: true, reply: "أحسنت! الاستدامة البيئية المستوحاة من التراث والمدعومة بالتقنية." },
                    { text: "أزرع نباتات زينة مستوردة تستهلك مياهاً كثيرة.", isCorrect: false, reply: "النخلة هي رمزنا وثروتنا، ويجب اختيار ما يناسب بيئتنا." }
                ]
            },
            {
                question: "الموقف 10: جمعت الآن الكثير من المقتنيات والقيم.. كيف تعرضها للعالم؟",
                options: [
                    { text: "أحتفظ بها في جهازي الشخصي فقط.", isCorrect: false, reply: "تراثنا يستحق أن يراه العالم!" },
                    { text: "أبرمج 'معرضاً افتراضياً' (VR) وأدعو طلاب العالم للتعرف على تراث المملكة.", isCorrect: true, reply: "نهاية مثالية! نشر الثقافة السعودية عالمياً يجعلك سفيراً حقيقياً للتأسيس." }
                ]
            }
        ];

        let currentStep = 0;
        let score = 0;

        function startGame() {
            currentStep = 0;
            score = 0;
            updateScore();
            loadScenario();
        }

        function loadScenario() {
            if (currentStep >= scenarios.length) {
                showResults();
                return;
            }

            const scenario = scenarios[currentStep];
            document.getElementById('scenario-text').innerText = scenario.question;
            document.getElementById('feedback').innerText = "";
            document.getElementById('feedback').style.color = "inherit";
            
            // تحديث شريط التقدم
            const progressPercentage = (currentStep / scenarios.length) * 100;
            document.getElementById('progress').style.width = progressPercentage + "%";

            const optionsContainer = document.getElementById('options-container');
            optionsContainer.innerHTML = ""; // مسح الخيارات السابقة

            scenario.options.forEach((opt, index) => {
                const btn = document.createElement('button');
                btn.className = "option-btn";
                btn.innerText = opt.text;
                btn.onclick = () => handleChoice(opt.isCorrect, opt.reply);
                optionsContainer.appendChild(btn);
            });
        }

        function handleChoice(isCorrect, replyText) {
            const feedbackEl = document.getElementById('feedback');
            const optionsContainer = document.getElementById('options-container');
            
            // تعطيل الأزرار بعد الاختيار
            Array.from(optionsContainer.children).forEach(btn => btn.disabled = true);

            feedbackEl.innerText = replyText;

            if (isCorrect) {
                feedbackEl.style.color = "green";
                score += 10;
            } else {
                feedbackEl.style.color = "red";
            }
            
            updateScore();

            setTimeout(() => {
                currentStep++;
                loadScenario();
            }, 3500); // الانتقال للسؤال التالي بعد 3.5 ثواني
        }

        function updateScore() {
            document.getElementById('score').innerText = score;
        }

        function showResults() {
            document.getElementById('game-screen').classList.add('hidden');
            const resultScreen = document.getElementById('result-screen');
            resultScreen.classList.remove('hidden');

            const finalMsg = document.getElementById('final-message');
            if (score >= 80) {
                finalMsg.innerText = `رائع جداً! لقد حصلت على ${score}/100. أنت حقاً "حارس التراث" الذي يربط ماضينا العريق بمستقبلنا المشرق.`;
            } else if (score >= 50) {
                finalMsg.innerText = `عمل جيد! حصلت على ${score}/100. لديك معرفة جيدة بالتراث، لكن يمكنك استخدام التقنية بشكل أفضل لخدمته.`;
            } else {
                finalMsg.innerText = `حاول مرة أخرى! حصلت على ${score}/100. تذكر أن الهدف هو توظيف التقنية لحماية ونشر التراث الوطني.`;
            }
        }
    </script>
</body>
</html>
