# frostlynxu ($FROSTLY)

Мем-токен в сети TON и браузерная мини-игра Frostly Runner. Символ проекта — чёрный кот.

[Сайт](https://frostlynxu-collab.github.io/) · [Играть](https://frostlynxu-collab.github.io/game.html) · [Исходники](https://github.com/frostlynxu-collab/frostlynxu-collab.github.io)

## Сайт и игра

Сайт — статические страницы `index.html` и `game.html` со встроенными CSS и JavaScript, размещённые на GitHub Pages. Сервер приложений и база данных не нужны.

Оформление — тёмно-серое, без неона и градиентов. На первом экране шесть основных кнопок: Играть, DeDust, Telegram, График, LiveCoinWatch, Контракт. На телефоне они расположены сеткой 2×3, на широком экране — 3×2.

Frostly Runner работает без подключения кошелька. Игровые очки сохраняются локально в браузере: это не криптовалюта, их нельзя вывести или обменять на $FROSTLY.

## Токен и комиссии

| Параметр | Значение |
|---|---|
| Название и тикер | frostlynxu · $FROSTLY |
| Сеть и стандарт | TON · Jetton TEP-74 |
| Общая эмиссия | 700 000 000 $FROSTLY |
| Decimals | 9 |
| Дополнительная эмиссия | `mintable: false`, подтверждено TonAPI |
| Налог проекта | 0% |
| Комиссия пула DeDust | 0,25%; отдельно оплачивается комиссия сети TON |
| Пара | FROSTLY / TON, DeDust CPMM v2 |

Контракт (jetton master):

```text
EQCsxqkemQ8J3_YepU5tkyezNPDfW3yHHSBtAATusHu46fv-
```

Пул DeDust:

```text
EQCwdFrcTA3sa9QJ8HUPqPvprGmGYDHBlji1VXAa3aKZ2CIM
```

Проверяйте токен по адресу контракта, а не по названию или тикеру.

## Автообновление цены и ликвидности

Цена, ликвидность и FDV загружаются при открытии сайта и затем каждые 30 секунд без перезагрузки. Резервы берутся из `get_pool_data` контракта DeDust CPMM v2 через TonAPI, курс TON/USD — из TonAPI rates. Баланс аккаунта пула и баланс его jetton-wallet не подменяют резервы AMM.

Цена = резерв TON / резерв FROSTLY × TON/USD. Ликвидность = 2 × резерв TON × TON/USD. FDV = цена × 700 000 000. Эмиссия — 700 млн токенов; FDV — её оценка в долларах, не деньги в пуле и не гарантия цены продажи.

При недоступности TonAPI используется GeckoTerminal с подписью запасного индексатора. Его данные могут отставать от контракта. При полной ошибке остаются последние успешные значения с прежним временем; до первой загрузки — прочерки. Можно нажать «Обновить». В скрытой вкладке и без сети опрос приостанавливается, после возврата или восстановления связи возобновляется. После ошибок пауза увеличивается до пяти минут.

### Проверка на 26.12.2026, 02:49 UTC

Контракт сообщил резервы 4.431191849 TON и 112 422 319.147562811 FROSTLY. При TON/USD 0.7285337384074193 расчёт даёт ликвидность примерно $6.46, цену $0.0000000287 и FDV $20.10. Это снимок проверки, не фиксированные значения: на сайте они загружаются заново.

## Ссылки

- [Сайт](https://frostlynxu-collab.github.io/)
- [Игра Frostly Runner](https://frostlynxu-collab.github.io/game.html)
- [Telegram-канал](https://t.me/frost_kripta)
- [DeDust: обмен TON → FROSTLY](https://dedust.io/swap/TON/EQCsxqkemQ8J3_YepU5tkyezNPDfW3yHHSBtAATusHu46fv-)
- [DeDust: пул](https://dedust.io/pools/EQCwdFrcTA3sa9QJ8HUPqPvprGmGYDHBlji1VXAa3aKZ2CIM)
- [Swap.coffee](https://swap.coffee/dex?inputCurrency=TON&outputCurrency=EQCsxqkemQ8J3_YepU5tkyezNPDfW3yHHSBtAATusHu46fv-)
- [Tonviewer: контракт, транзакции и холдеры](https://tonviewer.com/EQCsxqkemQ8J3_YepU5tkyezNPDfW3yHHSBtAATusHu46fv-)
- [GeckoTerminal: график пула](https://www.geckoterminal.com/ton/pools/EQCwdFrcTA3sa9QJ8HUPqPvprGmGYDHBlji1VXAa3aKZ2CIM)
- [LiveCoinWatch: ссылка из репозитория](https://www.livecoinwatch.com/price/frostlynxu-$FROSTLY)

Страница LiveCoinWatch открывается, но на момент проверки цена, контракт и история торгов не загрузились. Это не подтверждение одобрения листинга. [PR #7101 в tonkeeper/ton-assets](https://github.com/tonkeeper/ton-assets/pull/7101) с иконкой и метаданными жетона по последнему статусу в исходном документе ждёт проверки модераторов.

## Обмен и безопасность

Для обмена нужен кошелёк TON и TON на покупку и комиссии. Откройте DeDust по ссылке выше, подключите кошелёк и проверьте адрес контракта перед подтверждением операции.

Не передавайте сид-фразу и приватные ключи. Проект не просит переводов «для разблокировки» или «верификации». У токена низкая ликвидность; цена может резко меняться, возможна потеря всей вложенной суммы. Это не финансовая рекомендация.
