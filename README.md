<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>العد التنازلي لموعد نزول Stranger Things الموسم 5</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap" rel="stylesheet">
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Cairo', sans-serif; }
        body {
            background: linear-gradient(rgba(0,0,0,0.85), rgba(0,0,0,0.9)), 
                        url('https://images.unsplash.com/photo-1485846234645-a62644f84728?ixlib=rb-4.0.3&auto=format&fit=crop&w=2000&q=80');
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            color: #fff;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 30px 20px;
            text-align: center;
            position: relative;
            overflow-x: hidden;
        }
        .container { width: 100%; max-width: 800px; margin: 0 auto; z-index: 2; }
        h1 {
            font-size: 2.5rem;
            color: #e50a0a;
            margin-bottom: 30px;
            text-shadow: 0 0 10px rgba(229, 10, 10, 0.7);
            letter-spacing: 2px;
        }
        .countdown {
            display: flex;
            flex-direction: column;
            gap: 25px;
            margin: 40px 0;
            width: 100%;
        }
        .time-unit {
            background: rgba(0, 0, 0, 0.7);
            border: 2px solid #e50a0a;
            border-radius: 12px;
            padding: 25px 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            box-shadow: 0 0 20px rgba(229, 10, 10, 0.4);
        }
        .time-value { font-size: 4rem; font-weight: bold; color: #ffffff; text-shadow: 0 0 15px #e50a0a; margin-bottom: 10px; font-variant-numeric: tabular-nums; }
        .time-label { font-size: 1.5rem; color: #e50a0a; text-transform: uppercase; letter-spacing: 2px; }
        .message {
            background: rgba(0, 0, 0, 0.8);
            border: 2px solid #e50a0a;
            border-radius: 12px;
            padding: 25px;
            margin-top: 40px;
            box-shadow: 0 0 20px rgba(229, 10, 10, 0.4);
        }
        .message h2 { color: #e50a0a; font-size: 2rem; margin-bottom: 15px; text-shadow: 0 0 10px rgba(229, 10, 10, 0.7); }
        .message p { font-size: 1.2rem; line-height: 1.6; margin-bottom: 15px; }
        @media (max-width: 768px) {
            h1 { font-size: 2rem; }
            .time-value { font-size: 3rem; }
            .time-label { font-size: 1.2rem; }
            .message h2 { font-size: 1.7rem; }
            .message p { font-size: 1.1rem; }
        }
        @media (max-width: 480px) {
            h1 { font-size: 1.7rem; }
            .time-value { font-size: 2.5rem; }
            .time-label { font-size: 1rem; }
            .message h2 { font-size: 1.5rem; }
            .message p { font-size: 1rem; }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>العد التنازلي لموعد نزول Stranger Things الموسم 5</h1>
        
        <div class="countdown">
            <div class="time-unit">
                <div class="time-value" id="days">00</div>
                <div class="time-label">أيام</div>
            </div>
            <div class="time-unit">
                <div class="time-value" id="hours">00</div>
                <div class="time-label">ساعات</div>
            </div>
            <div class="time-unit">
                <div class="time-value" id="minutes">00</div>
                <div class="time-label">دقائق</div>
            </div>
            <div class="time-unit">
                <div class="time-value" id="seconds">00</div>
                <div class="time-label">ثواني</div>
            </div>
        </div>
        
        <div class="message">
            <h2>الموسم الخامس القادم!</h2>
            <p>انضم إلى الملايين حول العالم في انتظار الموسم الخامس والأخير من Stranger Things.</p>
            <p>ستعود الأحداث إلى هوكينز حيث يواجه الأصدقاء أعظم تحدٍ حتى الآن ضد القوى الشريرة من العالم المقلوب.</p>
            <p>26 نوفمبر 2025 - تاريخ لا تنساه!</p>
        </div>
    </div>

    <script>
        // تحديد تاريخ الهدف (26 نوفمبر 2025)
        const targetDate = new Date('2025-11-26T00:00:00');

        function updateCountdown() {
            const now = new Date();
            const difference = targetDate - now;
            
            if (difference <= 0) {
                document.getElementById('days').textContent = '00';
                document.getElementById('hours').textContent = '00';
                document.getElementById('minutes').textContent = '00';
                document.getElementById('seconds').textContent = '00';
                return;
            }
            
            const days = Math.floor(difference / (1000 * 60 * 60 * 24));
            const hours = Math.floor((difference % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((difference % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((difference % (1000 * 60)) / 1000);
            
            document.getElementById('days').textContent = days.toString().padStart(2, '0');
            document.getElementById('hours').textContent = hours.toString().padStart(2, '0');
            document.getElementById('minutes').textContent = minutes.toString().padStart(2, '0');
            document.getElementById('seconds').textContent = seconds.toString().padStart(2, '0');
        }

        setInterval(updateCountdown, 1000);
        updateCountdown();
    </script>
</body>
</html>
