<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <title>Обратная связь по сотрудникам</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 900px;
      margin: 40px auto;
    }
    h2 {
      margin-top: 40px;
    }
    input, textarea, button {
      width: 100%;
      margin-top: 10px;
      padding: 8px;
      font-size: 14px;
    }
    button {
      cursor: pointer;
    }
    .result {
      border: 1px solid #ccc;
      padding: 10px;
      margin-top: 10px;
    }
  </style>
</head>
<body>

  <h1>База обратной связи</h1>

  <h2>Добавить обратную связь</h2>
  <input id="fio" placeholder="ФИО" />
  <input id="staff_login" placeholder="Логин Staff" />
  <input id="phone" placeholder="Телефон" />
  <textarea id="feedback" placeholder="Обратная связь"></textarea>
  <button onclick="saveFeedback()">Сохранить</button>

  <h2>Поиск</h2>
  <input id="search" placeholder="ФИО / логин / телефон" />
  <button onclick="searchFeedback()">Найти</button>

  <div id="results"></div>

<script>
const API_URL = 'https://script.google.com/macros/s/AKfycbzMop7kVuvNmATN44E2SuBlI2RvESQRc8b7FEvNvyDguuKb4PVjsKKJvEEBlQiep4c/exec';

function saveFeedback() {
  const data = {
    fio: document.getElementById('fio').value,
    staff_login: document.getElementById('staff_login').value,
    phone: document.getElementById('phone').value,
    feedback: document.getElementById('feedback').value
  };

  fetch(API_URL, {
    method: 'POST',
    body: JSON.stringify(data)
  })
  .then(() => {
    alert('Сохранено');
    document.querySelectorAll('input, textarea').forEach(el => el.value = '');
  });
}

function searchFeedback() {
  const q = document.getElementById('search').value;
  fetch(API_URL + '?q=' + encodeURIComponent(q))
    .then(res => res.json())
    .then(data => {
      const results = document.getElementById('results');
      results.innerHTML = '';

      if (data.length === 0) {
        results.innerHTML = '<p>Ничего не найдено</p>';
        return;
      }

      data.forEach(item => {
        results.innerHTML += `
          <div class="result">
            <strong>${item.fio}</strong><br>
            Логин: ${item.staff_login}<br>
            Телефон: ${item.phone}<br>
            <p>${item.feedback}</p>
          </div>
        `;
      });
    });
}
</script>

</body>
</html>
# feedback-site
