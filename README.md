<!DOCTYPE html>
<html lang="kk">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Семинарға тіркелу</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #f4f7f6; display: flex; justify-content: center; align-items: center; height: 100vh; margin: 0; }
        .container { background: white; padding: 25px; border-radius: 10px; box-shadow: 0 4px 10px rgba(0,0,0,0.1); width: 100%; max-width: 350px; }
        h2 { text-align: center; color: #333; font-size: 1.2rem; }
        label { display: block; margin-top: 15px; color: #666; font-size: 0.9rem; }
        input, select { width: 100%; padding: 12px; margin-top: 5px; border: 1px solid #ddd; border-radius: 5px; box-sizing: border-box; font-size: 1rem; }
        button { width: 100%; padding: 12px; margin-top: 20px; border: none; border-radius: 5px; background-color: #28a745; color: white; font-size: 1rem; cursor: pointer; transition: 0.3s; }
        button:hover { background-color: #218838; }
        .success-msg { display: none; text-align: center; color: #28a745; font-weight: bold; margin-top: 20px; }
    </style>
</head>
<body>

<div class="container">
    <h2>Семинар қатысушыларын тіркеу</h2>
    <form id="registrationForm">
        <label for="name">Аты-жөніңіз (ФИО):</label>
        <input type="text" id="name" name="name" placeholder="Мысалы: Асанов А.А." required>

        <label for="school">Мектепті таңдаңыз:</label>
        <select id="school" name="school" required>
            <option value="" disabled selected>Тізімнен таңдаңыз...</option>
            <option value="Х.Мустафина атындағы мектеп-лицейі">№1 мектеп</option>
            <option value="Ю.Гагрин атындағы орта мектебі">Ю.Гагрин атындағы орта мектебі</option>
            <option value="М.В.Ломоносов атындағы орта мектебі">М.В.Ломоносов атындағы орта мектебі</option>
            <option value="М.Дәуленов атындағы орта мектебі">М.Дәуленов атындағы орта мектебі</option>
            </select>

        <button type="submit" id="submitBtn">Жіберу</button>
    </form>
    <div id="message" class="success-msg">Мәліметтер сәтті жіберілді! Рақмет.</div>
</div>

<script>
    const scriptURL = 'https://script.google.com/macros/s/AKfycbyEf5zTwcd7SqmTKcVaH4mO0ZePby0ULxgDjgDsYE4m4cql8JrZrejjcWHrgSrZeDc2CA/exec' // Сюда вставите ссылку после шага 2
    const form = document.getElementById('registrationForm')
    const msg = document.getElementById('message')
    const btn = document.getElementById('submitBtn')

    form.addEventListener('submit', e => {
        e.preventDefault()
        btn.disabled = true
        btn.innerText = 'Жіберілуде...'
        
        fetch(scriptURL, { method: 'POST', body: new FormData(form)})
            .then(response => {
                form.style.display = 'none'
                msg.style.display = 'block'
            })
            .catch(error => {
                alert('Қате кетті!', error.message)
                btn.disabled = false
                btn.innerText = 'Жіберу'
            })
    })
</script>

</body>
</html>
