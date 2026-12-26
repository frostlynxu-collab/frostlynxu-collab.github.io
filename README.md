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

## Снимок рынка на 26.12.2026

Источник — GeckoTerminal API, атрибуты указанного выше пула. Снимок получен 26.12.2026 в 02:23 UTC.

| Показатель API | Значение |
|---|---|
| `reserve_in_usd` — оценка резервов пула | 8.4971 USD |
| `base_token_price_usd` — цена FROSTLY | 0.00000002813719028 USD |
| `fdv_usd` — полностью разводнённая оценка | 19.696033196 USD |
| Объём торгов за 24 часа | 0 USD |

Это датированный снимок, а не текущие резервы. Разбивка резервов на TON и жетоны не подтверждена и здесь не приводится.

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
