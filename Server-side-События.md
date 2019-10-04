***
# (Client) Player

## Событие PlayerConnected
### Описание
Вызывается, когда игрок подключился к серверу

### Атрибут
`[ServerEvent(Event.PlayerConnected)]`

### Параметры
* Client `обязательный` - Игрок, который подключился

### Пример
```
[ServerEvent(Event.PlayerConnected)]
public void OnPlayerConnected (Client player)
{
    player.SendChatMessage("Добро пожаловать на сервер!");
}
```
