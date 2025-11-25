

// Максимально возможное количество записей за один запрос (можно изменить по API)
$limit = 50;

// Массив для хранения всех компаний
$allCompanies = [];

$start = 0; // начальный сдвиг для пагинации
do {
    // Формируем параметры запроса
    $queryParams = [
        'order' => ['ID' => 'ASC'],
        'filter' => [],
        'select' => ['ID', 'TITLE'],
        'start' => $start,
        'limit' => $limit
    ];

    // Собираем полный URL
    $fullUrl = $webhookUrl . '?' . http_build_query($queryParams);
    
    // Инициализация cURL
    $ch = curl_init();
    curl_setopt($ch, CURLOPT_URL, $fullUrl);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $response = curl_exec($ch);
    curl_close($ch);
    
    // Распарсить ответ API
    $result = json_decode($response, true);
    
    if (!$result || isset($result['error'])) {
        echo "Ошибка при получении данных: " . ($result['error_description'] ?? 'неизвестная ошибка');
        exit;
    }
    
    // Добавляем полученные компании в массив
    if (isset($result['result']) && is_array($result['result'])) {
        $allCompanies = array_merge($allCompanies, $result['result']);
    }

    // Проверяем, есть ли еще записи для выгрузки
    // Ограничения API: обычно есть параметры total и next, но если не — используем счетчик
    // Можно завершить, если количество полученных меньше лимита
    if (count($result['result']) < $limit) {
        break;
    }
    
    $start += $limit; // следующий сдвиг
    
} while (true);

?>
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8" />
<title>Список компаний</title>
</head>
<body>
<h1>Список компаний (Всего: <?php echo count($allCompanies); ?>)</h1>
<ul>
<?php
foreach ($allCompanies as $company) {
    echo '<li>ID: ' . htmlspecialchars($company['ID']) . ' — Название: ' . htmlspecialchars($company['TITLE']) . '</li>';
}
?>
</ul>
</body>
</html>
