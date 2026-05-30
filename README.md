<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Тест по педагогике и психологии младших школьников</title>
    <!-- Подключаем SortableJS для drag-and-drop порядка -->
    <script src="https://cdn.jsdelivr.net/npm/sortablejs@latest/Sortable.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
        }
        body {
            background: linear-gradient(145deg, #e0eafc 0%, #cfdef3 100%);
            padding: 30px 20px;
        }
        .test-wrapper {
            max-width: 1100px;
            margin: 0 auto;
        }
        .header {
            background: #1e2a47;
            color: white;
            padding: 25px 30px;
            border-radius: 40px 40px 20px 20px;
            margin-bottom: 30px;
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
        }
        .header h1 {
            font-size: 2rem;
            font-weight: 700;
            margin-bottom: 8px;
        }
        .header p {
            opacity: 0.85;
            font-size: 1rem;
        }
        .quiz-card {
            background: white;
            border-radius: 32px;
            padding: 30px;
            margin-bottom: 30px;
            box-shadow: 0 12px 25px rgba(0,0,0,0.05);
            transition: all 0.2s;
            border: 1px solid #e9eef3;
        }
        .question-title {
            font-size: 1.45rem;
            font-weight: 700;
            color: #0b2b40;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
        }
        .question-type {
            background: #eef2ff;
            font-size: 0.7rem;
            font-weight: 600;
            color: #1e3a8a;
            padding: 4px 12px;
            border-radius: 40px;
            letter-spacing: 0.5px;
        }
        .question-text {
            font-size: 1.1rem;
            color: #1f2d3d;
            margin-bottom: 20px;
            padding-left: 8px;
            border-left: 4px solid #3b82f6;
            padding-top: 4px;
            padding-bottom: 4px;
        }
        .options-area {
            margin: 15px 0 10px 0;
            padding-left: 12px;
        }
        .radio-group, .checkbox-group {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-bottom: 15px;
        }
        .radio-group label, .checkbox-group label {
            display: flex;
            align-items: center;
            gap: 12px;
            cursor: pointer;
            font-size: 1rem;
            color: #2c3e50;
            background: #f9fafc;
            padding: 8px 16px;
            border-radius: 60px;
            border: 1px solid #e2e8f0;
            transition: 0.2s;
        }
        .radio-group label:hover, .checkbox-group label:hover {
            background: #eef2ff;
            transform: translateX(5px);
        }
        input[type="radio"], input[type="checkbox"] {
            accent-color: #3b82f6;
            width: 18px;
            height: 18px;
            margin: 0;
        }
        .match-row {
            display: flex;
            align-items: center;
            gap: 20px;
            margin-bottom: 16px;
            flex-wrap: wrap;
            background: #f8fafc;
            padding: 12px 16px;
            border-radius: 20px;
        }
        .match-term {
            font-weight: 600;
            min-width: 130px;
            color: #0f3b5c;
        }
        .match-select {
            flex: 1;
            min-width: 200px;
            padding: 8px 12px;
            border-radius: 40px;
            border: 1px solid #cbd5e1;
            background: white;
            font-size: 0.9rem;
        }
        .sort-list {
            list-style: none;
            background: #f1f5f9;
            border-radius: 24px;
            padding: 10px;
            margin-top: 10px;
        }
        .sort-list li {
            background: white;
            margin: 8px 0;
            padding: 12px 18px;
            border-radius: 60px;
            border: 1px solid #cbd5e6;
            cursor: grab;
            box-shadow: 0 1px 2px rgba(0,0,0,0.05);
            display: flex;
            align-items: center;
            gap: 12px;
        }
        .sort-list li:active { cursor: grabbing; }
        .drag-icon {
            font-size: 1.2rem;
            color: #94a3b8;
        }
        .text-input {
            padding: 10px 16px;
            border-radius: 60px;
            border: 1px solid #cbd5e1;
            width: 100%;
            max-width: 400px;
            font-size: 0.95rem;
        }
        .truefalse-group {
            display: flex;
            gap: 20px;
            align-items: center;
            flex-wrap: wrap;
        }
        .truefalse-group label {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            background: #f1f5f9;
            padding: 8px 20px;
            border-radius: 40px;
            cursor: pointer;
        }
        .dropdown-question select {
            padding: 10px 20px;
            border-radius: 60px;
            background: white;
            border: 1px solid #cbd5e1;
            font-size: 0.95rem;
        }
        .btn-submit {
            background: linear-gradient(105deg, #1e3a8a, #3b82f6);
            border: none;
            color: white;
            font-size: 1.2rem;
            font-weight: 600;
            padding: 14px 32px;
            border-radius: 60px;
            cursor: pointer;
            width: 100%;
            margin: 15px 0 20px;
            transition: 0.25s;
            box-shadow: 0 6px 14px rgba(59,130,246,0.3);
        }
        .btn-submit:hover {
            transform: scale(0.98);
            background: linear-gradient(105deg, #0f2b6d, #2563eb);
        }
        .result-area {
            background: #eef2ff;
            border-radius: 28px;
            padding: 25px;
            text-align: center;
            margin-top: 25px;
            border-left: 6px solid #1e3a8a;
        }
        .score {
            font-size: 2.5rem;
            font-weight: 800;
            color: #0f2b6d;
        }
        .feedback {
            margin-top: 10px;
            font-size: 1rem;
            color: #2c3e66;
        }
        .reset-btn {
            background: transparent;
            border: 1.5px solid #94a3b8;
            padding: 8px 20px;
            border-radius: 40px;
            margin-top: 15px;
            cursor: pointer;
            font-weight: 500;
        }
        footer {
            text-align: center;
            font-size: 0.75rem;
            color: #4b5563;
            margin-top: 30px;
        }
        @media (max-width: 680px) {
            .quiz-card { padding: 20px; }
            .question-title { font-size: 1.2rem; }
        }
    </style>
</head>
<body>
<div class="test-wrapper">
    <div class="header">
        <h1>📚 Психолого-педагогический тест</h1>
        <p>Младший школьный возраст · Разные форматы заданий: выбор, соответствие, порядок, пропуск, верно/неверно</p>
    </div>

    <form id="quizForm">
        <!-- ВОПРОС 1: Одиночный выбор (радио) -->
        <div class="quiz-card" data-question="1">
            <div class="question-title">
                <span>Вопрос 1</span>
                <span class="question-type">📌 Одиночный выбор</span>
            </div>
            <div class="question-text">Кто из учёных разработал теорию периодизации, где младший школьный возраст соответствует ведущей учебной деятельности?</div>
            <div class="options-area radio-group" id="q1">
                <label><input type="radio" name="q1" value="vygotsky"> Л.С. Выготский</label>
                <label><input type="radio" name="q1" value="elkonin"> Д.Б. Эльконин</label>
                <label><input type="radio" name="q1" value="leontiev"> А.Н. Леонтьев</label>
                <label><input type="radio" name="q1" value="blonsky"> П.П. Блонский</label>
            </div>
        </div>

        <!-- ВОПРОС 2: Множественный выбор (checkbox) - познавательные способности -->
        <div class="quiz-card" data-question="2">
            <div class="question-title">
                <span>Вопрос 2</span>
                <span class="question-type">✅ Множественный выбор (несколько ответов)</span>
            </div>
            <div class="question-text">Какие из перечисленных качеств относят к познавательным способностям? (выберите все верные)</div>
            <div class="options-area checkbox-group" id="q2">
                <label><input type="checkbox" name="q2" value="vnimanie"> Внимание</label>
                <label><input type="checkbox" name="q2" value="harakter"> Характер</label>
                <label><input type="checkbox" name="q2" value="pamyat"> Память</label>
                <label><input type="checkbox" name="q2" value="temperament"> Темперамент</label>
                <label><input type="checkbox" name="q2" value="myshlenie"> Мышление</label>
            </div>
        </div>

        <!-- ВОПРОС 3: Соответствие (выпадающие списки) -->
        <div class="quiz-card" data-question="3">
            <div class="question-title">
                <span>Вопрос 3</span>
                <span class="question-type">🔗 Соответствие (выберите верную пару)</span>
            </div>
            <div class="question-text">Сопоставьте тип темперамента с его ключевой характеристикой:</div>
            <div class="options-area">
                <div class="match-row">
                    <span class="match-term">Холерик</span>
                    <select class="match-select" data-match="choleric">
                        <option value="">-- выберите --</option>
                        <option value="silnyi_neuravnov">Сильный, неуравновешенный, быстрый</option>
                        <option value="slabyi">Слабый, тревожный, быстро истощается</option>
                        <option value="inertnyi">Сильный, инертный, медлительный</option>
                        <option value="zhivoi">Сильный, подвижный, жизнерадостный</option>
                    </select>
                </div>
                <div class="match-row">
                    <span class="match-term">Сангвиник</span>
                    <select class="match-select" data-match="sanguine">
                        <option value="">-- выберите --</option>
                        <option value="silnyi_neuravnov">Сильный, неуравновешенный, быстрый</option>
                        <option value="slabyi">Слабый, тревожный, быстро истощается</option>
                        <option value="inertnyi">Сильный, инертный, медлительный</option>
                        <option value="zhivoi">Сильный, подвижный, жизнерадостный</option>
                    </select>
                </div>
                <div class="match-row">
                    <span class="match-term">Флегматик</span>
                    <select class="match-select" data-match="phlegmatic">
                        <option value="">-- выберите --</option>
                        <option value="silnyi_neuravnov">Сильный, неуравновешенный, быстрый</option>
                        <option value="slabyi">Слабый, тревожный, быстро истощается</option>
                        <option value="inertnyi">Сильный, инертный, медлительный</option>
                        <option value="zhivoi">Сильный, подвижный, жизнерадостный</option>
                    </select>
                </div>
                <div class="match-row">
                    <span class="match-term">Меланхолик</span>
                    <select class="match-select" data-match="melancholic">
                        <option value="">-- выберите --</option>
                        <option value="silnyi_neuravnov">Сильный, неуравновешенный, быстрый</option>
                        <option value="slabyi">Слабый, тревожный, быстро истощается</option>
                        <option value="inertnyi">Сильный, инертный, медлительный</option>
                        <option value="zhivoi">Сильный, подвижный, жизнерадостный</option>
                    </select>
                </div>
            </div>
        </div>

        <!-- ВОПРОС 4: Порядок (drag & drop) - этапы становления коммуникативных навыков -->
        <div class="quiz-card" data-question="4">
            <div class="question-title">
                <span>Вопрос 4</span>
                <span class="question-type">🔄 Установите правильный порядок (перетащите)</span>
            </div>
            <div class="question-text">Расположите этапы становления коммуникативных навыков у младших школьников в хронологическом порядке (от раннего к позднему):</div>
            <ul id="sortable-list" class="sort-list">
                <li data-id="1">🏁 Мотивационно-потребностный этап (6-7 лет)</li>
                <li data-id="2">🧩 Освоение операционального состава (7-8 лет)</li>
                <li data-id="3">🤝 Координация действий (8-9 лет)</li>
                <li data-id="4">🚀 Инициативная кооперация (9-11 лет)</li>
            </ul>
            <input type="hidden" id="orderResult" value="">
        </div>

        <!-- ВОПРОС 5: Пропущенное слово (текстовый ввод) -->
        <div class="quiz-card" data-question="5">
            <div class="question-title">
                <span>Вопрос 5</span>
                <span class="question-type">✍️ Вставьте пропущенное слово</span>
            </div>
            <div class="question-text">По мнению Л.С. Выготского, кризис 7 лет связан с утратой детской __________ и появлением внутренней позиции школьника.</div>
            <div><input type="text" id="missingWord" class="text-input" placeholder="Введите слово в нужной форме" autocomplete="off"></div>
        </div>

        <!-- ВОПРОС 6: Верно / Неверно -->
        <div class="quiz-card" data-question="6">
            <div class="question-title">
                <span>Вопрос 6</span>
                <span class="question-type">⚖️ Верно или неверно?</span>
            </div>
            <div class="question-text">Утверждение: «По мнению Д.Б. Эльконина, ведущей деятельностью младшего школьника является игра».</div>
            <div class="truefalse-group">
                <label><input type="radio" name="truefalse" value="true"> Верно</label>
                <label><input type="radio" name="truefalse" value="false"> Неверно</label>
            </div>
        </div>

        <!-- ВОПРОС 7: Выпадающий список (завершить фразу) -->
        <div class="quiz-card" data-question="7">
            <div class="question-title">
                <span>Вопрос 7</span>
                <span class="question-type">📥 Выберите вариант из списка</span>
            </div>
            <div class="question-text">Способность к анализу, синтезу, обобщению относится к ___________ механизмам способностей (по В.Д. Шадрикову).</div>
            <div class="dropdown-question">
                <select id="mechanismSelect">
                    <option value="">-- выберите --</option>
                    <option value="func">функциональным (врождённым)</option>
                    <option value="oper">операциональным (приобретённым)</option>
                    <option value="motiv">мотивационным</option>
                </select>
            </div>
        </div>

        <!-- ВОПРОС 8: Одиночный выбор (про самооценку) -->
        <div class="quiz-card" data-question="8">
            <div class="question-title">
                <span>Вопрос 8</span>
                <span class="question-type">📌 Одиночный выбор</span>
            </div>
            <div class="question-text">Какая методика используется для диагностики самооценки младших школьников с помощью изображения лестницы?</div>
            <div class="options-area radio-group" id="q8">
                <label><input type="radio" name="q8" value="kerra"> Тест Керна-Йирасика</label>
                <label><input type="radio" name="q8" value="lesenka"> Методика «Лесенка» (В.Г. Щур)</label>
                <label><input type="radio" name="q8" value="luskanova"> Анкета Н.Г. Лускановой</label>
                <label><input type="radio" name="q8" value="asv"> Опросник АСВ Эйдемиллера</label>
            </div>
        </div>

        <!-- ВОПРОС 9: Множественный выбор (акцентуации по Личко) -->
        <div class="quiz-card" data-question="9">
            <div class="question-title">
                <span>Вопрос 9</span>
                <span class="question-type">✅ Множественный выбор</span>
            </div>
            <div class="question-text">Какие из перечисленных акцентуаций характера выделял А.Е. Личко? (выберите все верные)</div>
            <div class="options-area checkbox-group" id="q9">
                <label><input type="checkbox" name="q9" value="gipertim"> Гипертимный</label>
                <label><input type="checkbox" name="q9" value="cikl"> Циклоидный</label>
                <label><input type="checkbox" name="q9" value="senz"> Сенситивный</label>
                <label><input type="checkbox" name="q9" value="flegm"> Флегматичный</label>
                <label><input type="checkbox" name="q9" value="lab"> Лабильный</label>
            </div>
        </div>

        <!-- ВОПРОС 10: Верно/неверно про учебную задачу -->
        <div class="quiz-card" data-question="10">
            <div class="question-title">
                <span>Вопрос 10</span>
                <span class="question-type">⚖️ Верно или неверно?</span>
            </div>
            <div class="question-text">Учебная задача по Д.Б. Эльконину — это просто конкретное задание (например, «решить 5 примеров»).</div>
            <div class="truefalse-group">
                <label><input type="radio" name="truefalse2" value="true"> Верно</label>
                <label><input type="radio" name="truefalse2" value="false"> Неверно</label>
            </div>
        </div>

        <button type="button" id="submitBtn" class="btn-submit">✨ ПРОВЕРИТЬ ТЕСТ ✨</button>
    </form>

    <div id="resultArea" class="result-area" style="display: none;">
        <div class="score" id="scoreDisplay">0 / 10</div>
        <div class="feedback" id="feedbackMsg"></div>
        <button id="resetBtn" class="reset-btn">⟳ Пройти заново</button>
    </div>
    <footer>Тест создан по материалам ГИА (психология, педагогика). Разные форматы заданий: одиночный/множественный выбор, соответствие, порядок, пропуск, верно/неверно, выпадающий список.</footer>
</div>

<script>
    // инициализация sortable
    const sortList = document.getElementById('sortable-list');
    let sortable = new Sortable(sortList, {
        animation: 250,
        onEnd: function() { updateOrderValue(); }
    });
    function updateOrderValue() {
        let items = sortList.querySelectorAll('li');
        let order = Array.from(items).map(li => li.getAttribute('data-id'));
        document.getElementById('orderResult').value = order.join(',');
    }
    updateOrderValue();

    // правильные ответы
    const answers = {
        q1: 'elkonin',
        q2: ['vnimanie','pamyat','myshlenie'],
        match: {
            choleric: 'silnyi_neuravnov',
            sanguine: 'zhivoi',
            phlegmatic: 'inertnyi',
            melancholic: 'slabyi'
        },
        orderCorrect: ['1','2','3','4'], // правильная последовательность data-id (мотивац, освоение, координация, кооперация)
        missingWordCorrect: 'непосредственности',
        truefalseCorrect: 'false',
        mechanismCorrect: 'oper',
        q8correct: 'lesenka',
        q9correct: ['gipertim','cikl','senz','lab'], // гипертимный, циклоидный, сенситивный, лабильный (флегматичный - не акцентуация по Личко)
        truefalse2Correct: 'false'
    };

    document.getElementById('submitBtn').addEventListener('click', function() {
        let total = 10;
        let correct = 0;

        // 1. Одиночный выбор (радио)
        let q1val = document.querySelector('input[name="q1"]:checked');
        if (q1val && q1val.value === answers.q1) correct++;

        // 2. Множественный выбор (чекбоксы q2)
        let q2checked = Array.from(document.querySelectorAll('input[name="q2"]:checked')).map(cb => cb.value);
        let q2correct = answers.q2.slice().sort();
        let q2user = q2checked.slice().sort();
        if (q2user.length === q2correct.length && q2user.every((v,i) => v === q2correct[i])) correct++;

        // 3. Соответствие (темпераменты)
        let matchCholeric = document.querySelector('[data-match="choleric"]').value;
        let matchSanguine = document.querySelector('[data-match="sanguine"]').value;
        let matchPhlegmatic = document.querySelector('[data-match="phlegmatic"]').value;
        let matchMelancholic = document.querySelector('[data-match="melancholic"]').value;
        let matchOk = (matchCholeric === answers.match.choleric && matchSanguine === answers.match.sanguine &&
                       matchPhlegmatic === answers.match.phlegmatic && matchMelancholic === answers.match.melancholic);
        if (matchOk) correct++;

        // 4. Порядок
        let userOrder = document.getElementById('orderResult').value;
        if (userOrder === answers.orderCorrect.join(',')) correct++;

        // 5. Пропущенное слово (регистронезависимо, убираем лишние пробелы)
        let missing = document.getElementById('missingWord').value.trim().toLowerCase();
        if (missing === answers.missingWordCorrect.toLowerCase()) correct++;

        // 6. Верно/неверно 1
        let tf = document.querySelector('input[name="truefalse"]:checked');
        if (tf && tf.value === answers.truefalseCorrect) correct++;

        // 7. Выпадающий список механизмов
        let mechSelect = document.getElementById('mechanismSelect').value;
        if (mechSelect === answers.mechanismCorrect) correct++;

        // 8. Одиночный выбор (лесенка)
        let q8val = document.querySelector('input[name="q8"]:checked');
        if (q8val && q8val.value === answers.q8correct) correct++;

        // 9. Множественный акцентуации Личко
        let q9checked = Array.from(document.querySelectorAll('input[name="q9"]:checked')).map(cb => cb.value);
        let q9correct = answers.q9correct.slice().sort();
        let q9user = q9checked.slice().sort();
        if (q9user.length === q9correct.length && q9user.every((v,i) => v === q9correct[i])) correct++;

        // 10. Верно/неверно 2 про учебную задачу
        let tf2 = document.querySelector('input[name="truefalse2"]:checked');
        if (tf2 && tf2.value === answers.truefalse2Correct) correct++;

        // отображение результата
        let resultDiv = document.getElementById('resultArea');
        let scoreSpan = document.getElementById('scoreDisplay');
        let feedbackSpan = document.getElementById('feedbackMsg');
        scoreSpan.innerText = `${correct} / ${total}`;
        if (correct === total) {
            feedbackSpan.innerHTML = '🎉 Превосходно! Вы отлично знаете психологию младшего школьника. 🎉';
        } else if (correct >= 7) {
            feedbackSpan.innerHTML = '👍 Хороший результат! Рекомендуем повторить некоторые разделы для углубления.';
        } else {
            feedbackSpan.innerHTML = '📘 Стоит ещё раз изучить материал. Воспользуйтесь ответами из файла для подготовки.';
        }
        resultDiv.style.display = 'block';
        window.scrollTo({ top: document.body.scrollHeight, behavior: 'smooth' });
    });

    // Сброс теста
    document.getElementById('resetBtn')?.addEventListener('click', function() {
        document.getElementById('quizForm').reset();
        // сбросить порядок в изначальное состояние
        let defaultOrder = ['1','2','3','4'];
        let items = sortList.querySelectorAll('li');
        let defaultItems = Array.from(items).sort((a,b) => {
            let idxA = defaultOrder.indexOf(a.getAttribute('data-id'));
            let idxB = defaultOrder.indexOf(b.getAttribute('data-id'));
            return idxA - idxB;
        });
        defaultItems.forEach(li => sortList.appendChild(li));
        updateOrderValue();
        // сбросить select соответствия
        document.querySelectorAll('.match-select').forEach(sel => sel.value = '');
        // скрыть результат
        document.getElementById('resultArea').style.display = 'none';
        // очистить текстовое поле
        document.getElementById('missingWord').value = '';
        window.scrollTo({ top: 0, behavior: 'smooth' });
    });
</script>
</body>
</html>
