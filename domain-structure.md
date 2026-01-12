<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Структура доменного имени</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 40px auto;
            padding: 0 20px;
            background-color: #f9f9f9;
            color: #333;
        }
        h1, h2 {
            color: #2c3e50;
        }
        .domain-level {
            margin: 15px 0;
            padding: 10px;
            background-color: #eef2f7;
            border-left: 4px solid #3498db;
        }
        footer {
            margin-top: 40px;
            font-size: 0.9em;
            color: #7f8c8d;
        }
    </style>
</head>
<body>
    <h1>Структура доменного имени моего сайта</h1>
    
    <p>Доменное имя — это удобочитаемый адрес сайта в интернете. Оно состоит из нескольких уровней иерархии, каждый из которых выполняет свою роль.</p>

    <p>Возьмём, к примеру, домен моего сайта:</p>
    <pre><code>https://ivan-petrov.github.io</code></pre>

    <p>Разберём его по уровням:</p>

    <div class="domain-level">
        <strong>1. Корневой домен (Root Domain / Top-Level Domain — TLD)</strong><br>
        Пример: <code>.io</code><br>
        Это домен верхнего уровня, управляется ICANN. Он указывает на тип или географию ресурса (.com, .org, .ru, .io и т.д.).
    </div>

    <div class="domain-level">
        <strong>2. Второй уровень (Second-Level Domain — SLD)</strong><br>
        Пример: <code>github</code><br>
        Это основная часть домена, которую регистрирует владелец. В случае GitHub Pages — это всегда <code>github</code>.
    </div>

    <div class="domain-level">
        <strong>3. Третий уровень (Subdomain / Third-Level Domain)</strong><br>
        Пример: <code>ivan-petrov</code><br>
        Это поддомен, который вы создаёте при регистрации аккаунта на GitHub. Именно он делает ваш сайт уникальным.
    </div>

    <p>Таким образом, полное доменное имя имеет вид:</p>
    <pre><code>ivan-petrov.github.io</code></pre>

    <p>И читается справа налево по уровням иерархии DNS.</p>

    <footer>
        <p>Опубликовано на GitHub Pages • 12 января 2026 г.</p>
    </footer>
</body>
</html>
