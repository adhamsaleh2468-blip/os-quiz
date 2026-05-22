<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>كويز نظم التشغيل - OS Quiz</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
            direction: rtl;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
        }

        .header p {
            font-size: 1.1em;
            opacity: 0.9;
        }

        .progress-bar {
            width: 100%;
            height: 6px;
            background: rgba(255, 255, 255, 0.3);
            margin-top: 20px;
            border-radius: 3px;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            background: #4ade80;
            width: 0%;
            transition: width 0.3s ease;
        }

        .content {
            padding: 40px;
        }

        .question-container {
            display: none;
            animation: fadeIn 0.3s ease;
        }

        .question-container.active {
            display: block;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .question-number {
            color: #667eea;
            font-weight: bold;
            margin-bottom: 10px;
            font-size: 0.9em;
        }

        .question-text {
            font-size: 1.3em;
            color: #333;
            margin-bottom: 25px;
            font-weight: 500;
        }

        .options-container {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .option {
            display: flex;
            align-items: center;
            padding: 15px;
            border: 2px solid #e5e7eb;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: #f9fafb;
        }

        .option:hover {
            border-color: #667eea;
            background: #f0f4ff;
        }

        .option input[type="radio"] {
            margin-left: 15px;
            cursor: pointer;
            width: 20px;
            height: 20px;
        }

        .option label {
            cursor: pointer;
            flex-grow: 1;
            font-size: 1.1em;
            color: #333;
        }

        .option.selected {
            border-color: #667eea;
            background: #e8eef7;
        }

        .option.correct {
            border-color: #4ade80;
            background: #dcfce7;
        }

        .option.incorrect {
            border-color: #ef4444;
            background: #fee2e2;
        }

        .button-group {
            display: flex;
            gap: 15px;
            margin-top: 40px;
            justify-content: space-between;
        }

        button {
            padding: 12px 30px;
            font-size: 1.1em;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 600;
        }

        .btn-previous {
            background: #e5e7eb;
            color: #333;
        }

        .btn-previous:hover {
            background: #d1d5db;
        }

        .btn-next {
            background: #667eea;
            color: white;
            margin-left: auto;
        }

        .btn-next:hover {
            background: #5568d3;
        }

        .btn-next:disabled {
            background: #cbd5e1;
            cursor: not-allowed;
        }

        .results-container {
            display: none;
            text-align: center;
            animation: fadeIn 0.3s ease;
        }

        .results-container.active {
            display: block;
        }

        .score-circle {
            width: 200px;
            height: 200px;
            border-radius: 50%;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            margin: 30px auto;
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
        }

        .score-value {
            font-size: 3em;
            font-weight: bold;
        }

        .score-label {
            font-size: 1.2em;
            margin-top: 10px;
        }

        .result-message {
            font-size: 1.5em;
            color: #333;
            margin: 30px 0;
            font-weight: 600;
        }

        .result-details {
            background: #f3f4f6;
            padding: 20px;
            border-radius: 8px;
            margin: 20px 0;
            text-align: right;
        }

        .detail-item {
            display: flex;
            justify-content: space-between;
            padding: 10px 0;
            border-bottom: 1px solid #e5e7eb;
            font-size: 1.1em;
        }

        .detail-item:last-child {
            border-bottom: none;
        }

        .btn-restart {
            background: #667eea;
            color: white;
            margin-top: 30px;
            padding: 15px 40px;
            font-size: 1.2em;
        }

        .btn-restart:hover {
            background: #5568d3;
        }

        .start-screen {
            display: none;
            text-align: center;
            animation: fadeIn 0.3s ease;
        }

        .start-screen.active {
            display: block;
        }

        .start-screen h2 {
            color: #333;
            font-size: 2em;
            margin: 30px 0;
        }

        .start-screen p {
            color: #666;
            font-size: 1.1em;
            margin: 15px 0;
            line-height: 1.6;
        }

        .btn-start {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            margin-top: 30px;
            padding: 15px 50px;
            font-size: 1.2em;
        }

        .btn-start:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(102, 126, 234, 0.3);
        }

        .info-box {
            background: #fffbeb;
            border-right: 4px solid #f59e0b;
            padding: 15px;
            border-radius: 5px;
            margin: 20px 0;
            text-align: right;
            color: #92400e;
        }

        .timer {
            font-size: 0.9em;
            color: #666;
            margin-top: 20px;
        }

        @media (max-width: 768px) {
            .header h1 {
                font-size: 1.8em;
            }

            .content {
                padding: 20px;
            }

            .question-text {
                font-size: 1.1em;
            }

            .score-circle {
                width: 150px;
                height: 150px;
            }

            .score-value {
                font-size: 2.2em;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🎓 كويز نظم التشغيل</h1>
            <p>Operating Systems Final Exam Quiz</p>
            <div class="progress-bar">
                <div class="progress-fill" id="progressFill"></div>
            </div>
        </div>

        <div class="content">
            <!-- Start Screen -->
            <div class="start-screen active" id="startScreen">
                <h2>مرحباً بك في كويز نظم التشغيل! 👋</h2>
                <p>هذا الكويز يحتوي على مجموعة من الأسئلة عن نظم التشغيل والذاكرة والمعالجات</p>
                <div class="info-box">
                    <strong>📊 معلومات الكويز:</strong><br>
                    عدد الأسئلة: <span id="totalQuestions">0</span><br>
                    يمكنك العودة للأسئلة السابقة في أي وقت
                </div>
                <button class="btn-start" onclick="startQuiz()">ابدأ الكويز الآن</button>
            </div>

            <!-- Questions Container -->
            <div id="quizContainer"></div>

            <!-- Results Screen -->
            <div class="results-container" id="resultsContainer">
                <h2>🎉 انتهيت من الكويز!</h2>
                <div class="score-circle">
                    <div class="score-value" id="finalScore">0%</div>
                    <div class="score-label">النتيجة النهائية</div>
                </div>
                <p class="result-message" id="resultMessage"></p>
                <div class="result-details">
                    <div class="detail-item">
                        <span>الإجابات الصحيحة</span>
                        <span id="correctAnswers">0 / 0</span>
                    </div>
                    <div class="detail-item">
                        <span>نسبة النجاح</span>
                        <span id="successRate">0%</span>
                    </div>
                    <div class="detail-item">
                        <span>الوقت المستغرق</span>
                        <span id="timeSpent">0 دقيقة</span>
                    </div>
                </div>
                <button class="btn-restart" onclick="restartQuiz()">أعد الكويز</button>
            </div>
        </div>
    </div>

    <script>
        const questions = [
            {
                question: "الوقت المنتظر لـ P2 هو",
                options: ["12", "19", "20"],
                correct: 1
            },
            {
                question: "TAT لـ P3 هو",
                options: ["23", "28", "29"],
                correct: 2
            },
            {
                question: "متوسط TAT هو",
                options: ["20.25", "23.25", "24.25"],
                correct: 2
            },
            {
                question: "متوسط WT هو",
                options: ["15", "17", "19"],
                correct: 1
            },
            {
                question: "وقت الاستجابة لـ P1 هو",
                options: ["0", "3", "5"],
                correct: 0
            },
            {
                question: "وقت الوصول لـ P4 هو",
                options: ["2", "1", "0"],
                correct: 2
            },
            {
                question: "TAT لـ P2 هو",
                options: ["15", "16", "17"],
                correct: 1
            },
            {
                question: "وقت التنفيذ المتبقي في الدورة الأولى لـ P1 هو",
                options: ["15", "7", "3"],
                correct: 1
            },
            {
                question: "وقت التنفيذ المتبقي في الدورة الثالثة لـ P2 هو",
                options: ["3", "1", "0"],
                correct: 2
            },
            {
                question: "ما هي الخاصية الأساسية للذاكرة الرئيسية؟",
                options: ["يمكن الوصول إليها مباشرة من المعالج", "أبطأ من الذاكرة الثانوية", "تخزن البيانات بشكل دائم"],
                correct: 0
            },
            {
                question: "GUI ترمز إلى",
                options: ["Graphical User Interface", "Global User Interface", "Graphic Utility Integration"],
                correct: 0
            },
            {
                question: "الغرض الأساسي من دمج Paging و Segmentation هو",
                options: ["جعل جداول الذاكرة قابلة للإدارة", "تقليل سرعة المعالج", "زيادة حجم القرص"],
                correct: 0
            },
            {
                question: "Non-Contiguous Memory Allocation هو",
                options: ["تخصيص الذاكرة في كتل متعددة غير متجاورة", "تخزين البيانات فقط في الذاكرة المؤقتة", "تخصيص الذاكرة فقط لنظام التشغيل"],
                correct: 0
            },
            {
                question: "الميزة الرئيسية لـ Non-Contiguous Memory Allocation هي",
                options: ["إزالة الذاكرة الافتراضية", "تخزين البيانات فقط في الذاكرة المؤقتة", "تقليل التجزئة الخارجية"],
                correct: 2
            },
            {
                question: "في Non-Contiguous Memory Allocation، يتم تخزين العملية في",
                options: ["مواقع مختلفة في الذاكرة الفعلية", "الذاكرة الثانوية فقط", "المسجلات فقط"],
                correct: 0
            },
            {
                question: "تقسم Paging الذاكرة إلى كتل بحجم ثابت تسمى",
                options: ["Pages", "Segments", "Frames"],
                correct: 0
            },
            {
                question: "في Paging، تقع Frames في",
                options: ["الذاكرة الثانوية", "الذاكرة الرئيسية", "الذاكرة المؤقتة فقط"],
                correct: 1
            },
            {
                question: "العنوان المنطقي في Paging يتكون من",
                options: ["رقم الكتلة والكلمة", "رقم الصفحة وإزاحة الصفحة", "رقم القطاع والحد"],
                correct: 1
            },
            {
                question: "جدول الصفحات يقوم بتخزين",
                options: ["أولويات العمليات", "أرقام الإطارات المقابلة لأرقام الصفحات", "عناوين القرص فقط"],
                correct: 1
            },
            {
                question: "في Paging، حجم الصفحة عادة يكون",
                options: ["أكبر من حجم الإطار", "مساوياً لحجم الإطار", "أصغر من حجم الإطار"],
                correct: 1
            },
            {
                question: "MMU ترمز إلى",
                options: ["Memory Management Unit", "Multi Mapping Unit", "Memory Mapping Utility"],
                correct: 0
            },
            {
                question: "الوحدة المسؤولة عن تحويل العناوين المنطقية إلى فعلية هي",
                options: ["المترجم", "MMU", "الذاكرة المؤقتة"],
                correct: 1
            },
            {
                question: "Segmentation توفر",
                options: ["وجهة نظر المستخدم للعملية", "وجهة نظر الأجهزة للذاكرة", "إدارة القرص فقط"],
                correct: 0
            },
            {
                question: "في Segmentation، يتم تقسيم البرنامج إلى",
                options: ["كتل بحجم متغير", "كتل بحجم ثابت", "كتل بحجم ثابت ديناميكياً"],
                correct: 0
            },
            {
                question: "جدول القطاعات يحتوي على",
                options: ["تعليمات CPU فقط", "عنوان القاعدة والحد", "أسماء الملفات"],
                correct: 1
            },
            {
                question: "عنوان القاعدة في جدول القطاعات يحدد",
                options: ["عنوان البداية الفعلي للقطاع", "عنوان نهاية الذاكرة", "رقم الصفحة"],
                correct: 0
            },
            {
                question: "حقل الحد في جدول القطاعات يحدد",
                options: ["طول القطاع", "عدد الصفحات", "حجم الذاكرة المؤقتة"],
                correct: 0
            },
            {
                question: "العنوان المنطقي في Segmentation يتكون من",
                options: ["رقم القطاع والإزاحة", "عنوان القاعدة والحد", "رقم الإطار والإزاحة"],
                correct: 0
            },
            {
                question: "في Paging، تولد وحدة المعالجة المركزية أي نوع من العناوين؟",
                options: ["العنوان الفعلي", "العنوان المنطقي", "العنوان المطلق"],
                correct: 1
            },
            {
                question: "RAM ترمز إلى",
                options: ["Read Access Memory", "Rapid Access Memory", "Random Access Memory"],
                correct: 2
            },
            {
                question: "ما الذي لا يعتبر نوع من أنواع الذاكرة في الحاسوب؟",
                options: ["المسجلات", "المترجم", "ROM"],
                correct: 1
            },
            {
                question: "أي من الذاكرة التالية يستخدمها المعالج مباشرة للمعالجة؟",
                options: ["الذاكرة الثالثية", "القرص الصلب", "RAM"],
                correct: 2
            },
            {
                question: "يُصنف التالي كذاكرة ثانوية",
                options: ["المسجلات", "القرص الصلب", "الذاكرة المؤقتة"],
                correct: 1
            },
            {
                question: "لماذا تسمى RAM بـ 'random-access' memory؟",
                options: ["يمكن الوصول إلى البيانات بأي ترتيب", "تخزن بيانات عشوائية فقط", "يتم الوصول إلى البيانات بشكل متسلسل"],
                correct: 0
            },
            {
                question: "أي نوع من الذاكرة الأسرع بين التالية؟",
                options: ["الذاكرة المؤقتة", "الذاكرة الثالثية", "القرص الصلب"],
                correct: 0
            },
            {
                question: "GUI حل محل أي نوع من الواجهات؟",
                options: ["واجهة سطر الأوامر (CLI)", "الواجهة العصبية", "واجهة الصوت فقط"],
                correct: 0
            },
            {
                question: "تطبيقات المستخدم يتم تنفيذها من",
                options: ["الذاكرة الرئيسية", "القرص الصلب", "الذاكرة المؤقتة"],
                correct: 0
            },
            {
                question: "في أي عقد حدث التطور الرئيسي لـ GUI؟",
                options: ["1980s", "1990s", "1960s"],
                correct: 0
            },
            {
                question: "في واجهة GUI، يتفاعل المستخدمون مع النظام باستخدام",
                options: ["الأكواد الثنائية", "النوافذ والأيقونات والقوائم والفأرة", "أوامر صوتية فقط"],
                correct: 1
            },
            {
                question: "الذاكرة الرئيسية تستطيع استيعاب",
                options: ["نظام التشغيل والتطبيقات أثناء التنفيذ", "ملفات النظام فقط", "نظام التشغيل فقط"],
                correct: 0
            },
            {
                question: "لماذا تعتبر الذاكرة الرئيسية متطايرة؟",
                options: ["تفقد البيانات عند إيقاف الكهرباء", "مكلفة الثمن", "تخزن بيانات كبيرة"],
                correct: 0
            },
            {
                question: "الذاكرة الرئيسية تحتفظ بالأكواد والبيانات",
                options: ["فقط طالما الحاسوب مشغل", "بشكل دائم", "للنظام فقط"],
                correct: 0
            },
            {
                question: "بعد بدء النظام، يجب تحميل نظام التشغيل والبرامج في الذاكرة الرئيسية من",
                options: ["المسجلات", "الذاكرة المؤقتة", "الذاكرة الثانوية أو الثالثية"],
                correct: 2
            },
            {
                question: "أي مما يلي يصف الذاكرة الرئيسية بشكل أفضل؟",
                options: ["تستخدم للنسخ الاحتياطي فقط", "متطايرة وقابلة للوصول المباشر من المعالج", "وحدة التخزين الدائم"],
                correct: 1
            },
            {
                question: "أين تم تطوير مفهوم GUI لأول مرة؟",
                options: ["IBM Research", "Xerox PARC", "Microsoft Labs"],
                correct: 1
            },
            {
                question: "GUI يحسّن بشكل أساسي",
                options: ["سرعة الأجهزة", "تجربة المستخدم", "أمان الشبكة"],
                correct: 1
            },
            {
                question: "أي من التالي ليس مكون من مكونات GUI؟",
                options: ["الفأرة", "المترجم", "القوائم"],
                correct: 1
            },
            {
                question: "إحدى المميزات الرئيسية لـ GUI هي",
                options: ["صعوبة الاستخدام", "أسهل للمستخدمين العاديين", "تعمل على الخوادم فقط"],
                correct: 1
            },
            {
                question: "أي نظام تشغيل لعب دوراً كبيراً في نشر GUI؟",
                options: ["MS-DOS", "Microsoft Windows", "Linux Kernel"],
                correct: 1
            },
            {
                question: "أي من التالي صحيح عن RAM؟",
                options: ["RAM غير متطايرة", "RAM تحتفظ بالبيانات فقط طالما الحاسوب مشغل", "RAM لا تستطيع تخزين البرامج"],
                correct: 1
            },
            {
                question: "أي من التالي مثال على الذاكرة الثانوية؟",
                options: ["المسجلات", "القرص الصلب", "الذاكرة المؤقتة"],
                correct: 1
            },
            {
                question: "أي شركة ساعدت في نشر GUI من خلال نظام التشغيل المبكر؟",
                options: ["Samsung", "Apple", "Oracle"],
                correct: 1
            },
            {
                question: "أنظمة التشغيل الحديثة تدعم عادة أي نوع من الواجهات؟",
                options: ["بطاقات مثقوبة", "واجهات اللمس", "معالجة الدفعات"],
                correct: 1
            },
            {
                question: "واجهات اللمس تستخدم بشكل أساسي في",
                options: ["الحاسبات العملاقة", "الهواتف الذكية والأجهزة اللوحية", "أنظمة الحاسبات الكبيرة"],
                correct: 1
            },
            {
                question: "واجهات الصوت تسمح للمستخدمين بالتفاعل مع الأنظمة باستخدام",
                options: ["التعليمات المطبوعة", "الأوامر الصوتية", "الكتابة بلوحة المفاتيح"],
                correct: 1
            },
            {
                question: "أي من التالي مثال على مساعد صوتي؟",
                options: ["Windows Explorer", "Google Assistant", "Notepad"],
                correct: 1
            },
            {
                question: "مثال آخر لواجهة قائمة على الصوت هو",
                options: ["Linux Terminal", "Siri", "Control Panel"],
                correct: 1
            },
            {
                question: "التفاعلات المدفوعة بالذكاء الاصطناعي في نظم التشغيل الحديثة تساعد في",
                options: ["تقليل المساحة التخزينية فقط", "تحسين تجربة المستخدم والأتمتة", "استبدال الأجهزة تماماً"],
                correct: 1
            },
            {
                question: "أي نوع من الذاكرة يستخدم للتخزين طويل المدى؟",
                options: ["RAM", "القرص الصلب", "الذاكرة المؤقتة"],
                correct: 1
            },
            {
                question: "أي ذاكرة تفقد محتوياتها عند فصل التيار الكهربائي؟",
                options: ["RAM", "القرص الصلب", "الذاكرة المؤقتة"],
                correct: 0
            },
            {
                question: "ما هو أول مورد مهم في الحاسوب بعد المعالج؟",
                options: ["أجهزة الإدخال", "البرامج", "الذاكرة"],
                correct: 2
            },
            {
                question: "أي نوع من الذاكرة يعرّف بأنه الذاكرة الرئيسية؟",
                options: ["RAM", "القرص الصلب", "الذاكرة المؤقتة"],
                correct: 0
            },
            {
                question: "الخاصية الرئيسية لـ Paging هي",
                options: ["الأسرع من Segmentation", "تقسيم الذاكرة المنطقية إلى صفحات بحجم ثابت", "تستخدم الكثير من الموارد"],
                correct: 1
            },
            {
                question: "فائدة رئيسية من Paging هي",
                options: ["تقليل التخزين على القرص", "تجنب التجزئة الخارجية", "يتطلب ذاكرة متجاورة"],
                correct: 1
            },
            {
                question: "في Non-Contiguous allocation، الذاكرة الفعلية مقسمة إلى",
                options: ["الخيوط", "الإطارات", "المتغيرات"],
                correct: 1
            },
            {
                question: "المكون الذي يترجم العناوين المنطقية إلى عناوين فعلية في Paging هو",
                options: ["المترجم", "جدول الصفحات", "القرص الصلب"],
                correct: 1
            },
            {
                question: "Non-Contiguous allocation مرتبط عادة بـ",
                options: ["ضغط الملفات", "أنظمة الذاكرة الافتراضية", "إدارة الطابعات"],
                correct: 1
            },
            {
                question: "ما هو المقصود بـ Non-Contiguous allocation؟",
                options: ["الذاكرة لا تنقسم", "تخصيص الذاكرة في كتل متعددة غير متجاورة", "تخزين البيانات فقط في الذاكرة المؤقتة"],
                correct: 1
            },
            {
                question: "Non-Contiguous allocation يساعد في تقليل",
                options: ["سرعة المعالج", "التجزئة الخارجية", "الوصول إلى القرص"],
                correct: 1
            },
            {
                question: "أي من التالي عيب من عيوب Non-Contiguous allocation؟",
                options: ["زيادة التجزئة", "يصعب على المعالج الوصول إلى مواقع الذاكرة المشتتة", "الذاكرة لا يمكن مشاركتها"],
                correct: 1
            },
            {
                question: "صحيح عن Non-Contiguous allocation",
                options: ["لا يمكنه دعم الذاكرة الافتراضية", "العملية يمكنها احتلال مواقع منفصلة في الذاكرة", "يزيد التجزئة الخارجية فقط"],
                correct: 1
            },
            {
                question: "الخريطة بين الصفحات المنطقية والإطارات الفعلية يتم التعامل معها بواسطة",
                options: ["المترجم", "جدول الصفحات", "الذاكرة المؤقتة"],
                correct: 1
            },
            {
                question: "الخيوط على مستوى المستخدم والخيوط على مستوى النواة هي",
                options: ["نفس الشيء", "أنواع مختلفة من الخيوط", "تستخدم نفس الموارد"],
                correct: 1
            },
            {
                question: "CLI ترمز إلى",
                options: ["Computer Language Interface", "Command Line Interface", "Control Line Input"],
                correct: 1
            },
            {
                question: "في أي فترة أصبح CLI شهيراً؟",
                options: ["1950s–1960s", "1960s–1970s", "1980s–1990s"],
                correct: 1
            },
            {
                question: "ما المقصود بـ 'multiplexing' خيوط المستخدم على خيوط النواة؟",
                options: ["تجاهل خيوط النواة", "تشغيل الخيوط بشكل متسلسل فقط", "تعيين خيوط متعددة للمستخدم إلى خيط واحد أو أكثر من خيوط النواة"],
                correct: 2
            },
            {
                question: "خيوط النواة مسؤولة عن",
                options: ["التفاعل المباشر مع جدولة نظام التشغيل", "التشغيل فقط في مساحة المستخدم", "إدارة منطق التطبيق فقط"],
                correct: 0
            },
            {
                question: "Many-to-Many threading model يسمح بـ",
                options: ["خيوط متعددة على مستوى المستخدم تعيين لخيوط نواة متعددة", "تعيين واحد لواحد فقط", "تعيين مستوى الأجهزة"],
                correct: 0
            },
            {
                question: "يسمح نموذج Hybrid threading بـ",
                options: ["خيط واحد فقط", "خيوط متعددة على مستوى المستخدم يعيين لخيوط نواة متعددة", "لا توجد خيوط نواة"],
                correct: 1
            },
            {
                question: "مساعد صوتي شهير هو",
                options: ["Windows Explorer", "Google Assistant", "Notepad"],
                correct: 1
            }
        ];

        let currentQuestion = 0;
        let userAnswers = [];
        let quizStartTime = 0;
        let quizEndTime = 0;

        function initQuiz() {
            document.getElementById('totalQuestions').textContent = questions.length;
            renderQuizContainer();
        }

        function renderQuizContainer() {
            const quizContainer = document.getElementById('quizContainer');
            quizContainer.innerHTML = '';

            questions.forEach((q, index) => {
                const questionDiv = document.createElement('div');
                questionDiv.className = `question-container ${index === 0 ? 'active' : ''}`;
                questionDiv.id = `question-${index}`;

                let optionsHTML = '';
                q.options.forEach((option, optionIndex) => {
                    optionsHTML += `
                        <label class="option">
                            <input type="radio" name="question-${index}" value="${optionIndex}" 
                                ${userAnswers[index] === optionIndex ? 'checked' : ''}>
                            <span>${option}</span>
                        </label>
                    `;
                });

                questionDiv.innerHTML = `
                    <div class="question-number">السؤال ${index + 1} من ${questions.length}</div>
                    <div class="question-text">${q.question}</div>
                    <div class="options-container">${optionsHTML}</div>
                `;

                // Add event listeners
                const radios = questionDiv.querySelectorAll('input[type="radio"]');
                radios.forEach(radio => {
                    radio.addEventListener('change', (e) => {
                        userAnswers[index] = parseInt(e.target.value);
                        updateButtonStates();
                    });
                });

                quizContainer.appendChild(questionDiv);
            });

            updateButtonStates();
        }

        function startQuiz() {
            document.getElementById('startScreen').classList.remove('active');
            document.getElementById('quizContainer').parentElement.style.display = 'block';
            quizStartTime = new Date();
            updateProgress();
        }

        function updateProgress() {
            const percentage = (currentQuestion / questions.length) * 100;
            document.getElementById('progressFill').style.width = percentage + '%';
        }

        function updateButtonStates() {
            const prevBtn = document.querySelector('.btn-previous');
            const nextBtn = document.querySelector('.btn-next');

            if (!prevBtn) {
                const buttonGroup = document.createElement('div');
                buttonGroup.className = 'button-group';
                buttonGroup.innerHTML = `
                    <button class="btn-previous" onclick="previousQuestion()">← السؤال السابق</button>
                    <button class="btn-next" onclick="nextQuestion()">السؤال التالي →</button>
                `;
                document.querySelector('.content').appendChild(buttonGroup);
            }

            const nextButton = document.querySelector('.btn-next');
            if (currentQuestion === questions.length - 1) {
                nextButton.textContent = 'إنهاء الكويز ✓';
                nextButton.onclick = () => finishQuiz();
            } else {
                nextButton.textContent = 'السؤال التالي →';
                nextButton.onclick = () => nextQuestion();
            }

            document.querySelector('.btn-previous').style.display = currentQuestion === 0 ? 'none' : 'inline-block';
        }

        function nextQuestion() {
            if (currentQuestion < questions.length - 1) {
                document.getElementById(`question-${currentQuestion}`).classList.remove('active');
                currentQuestion++;
                document.getElementById(`question-${currentQuestion}`).classList.add('active');
                updateProgress();
                updateButtonStates();
                window.scrollTo(0, document.querySelector('.content').offsetTop);
            }
        }

        function previousQuestion() {
            if (currentQuestion > 0) {
                document.getElementById(`question-${currentQuestion}`).classList.remove('active');
                currentQuestion--;
                document.getElementById(`question-${currentQuestion}`).classList.add('active');
                updateProgress();
                updateButtonStates();
                window.scrollTo(0, document.querySelector('.content').offsetTop);
            }
        }

        function finishQuiz() {
            quizEndTime = new Date();
            const correct = userAnswers.filter((answer, index) => answer === questions[index].correct).length;
            const percentage = (correct / questions.length) * 100;
            const timeSpent = Math.round((quizEndTime - quizStartTime) / 60000);

            document.getElementById('quizContainer').style.display = 'none';
            document.querySelector('.button-group').style.display = 'none';
            document.getElementById('resultsContainer').classList.add('active');

            document.getElementById('finalScore').textContent = Math.round(percentage) + '%';
            document.getElementById('correctAnswers').textContent = correct + ' / ' + questions.length;
            document.getElementById('successRate').textContent = Math.round(percentage) + '%';
            document.getElementById('timeSpent').textContent = timeSpent + ' دقيقة';

            let message = '';
            if (percentage >= 80) {
                message = '🌟 ممتاز! أداء رائع جداً!';
            } else if (percentage >= 60) {
                message = '👍 جيد! أداء متوسط حسن';
            } else if (percentage >= 40) {
                message = '📚 تحتاج إلى مراجعة المزيد';
            } else {
                message = '💪 حاول مرة أخرى وستنجح!';
            }
            document.getElementById('resultMessage').textContent = message;

            updateProgress();
        }

        function restartQuiz() {
            currentQuestion = 0;
            userAnswers = [];
            document.getElementById('resultsContainer').classList.remove('active');
            document.getElementById('startScreen').classList.add('active');
            document.getElementById('progressFill').style.width = '0%';
            renderQuizContainer();
            document.querySelector('.button-group').style.display = 'flex';
        }

        // Initialize on page load
        initQuiz();
    </script>
</body>
</html># os-quiz
