# onClickedHud
```javascript
onHudClicked ( worldHud target = null, Function callback )
```

> Событие клика по HUD

**Аргументы** 

* **callback**: Функция обратного вызова

**Необязательные аргументы**

* **target**: HUD события

**Пример**

```javascript
onHudClicked(function(data) {
	console.log('Clicked on: "' + this.text + '"');
});
```

***

# onMouseEnterHud
```javascript
onHudMouseEnter ( worldHud target = null, Function callback )
```

> Событие входа мышки в HUD

**Аргументы** 

* **callback**: Функция обратного вызова

**Необязательные аргументы**

* **target**: HUD события

**Пример**

```javascript
onHudMouseEnter(function(data) {
	console.log('Mouse enter to: "' + this.text + '"');
});
```

***

# onMouseLeaveHud
```javascript
onHudMouseLeave ( worldHud target = null, Function callback )
```

> Событие выхода мышки из HUD

**Аргументы** 

* **callback**: Функция обратного вызова

**Необязательные аргументы**

* **target**: HUD события

**Пример**

```javascript
onHudMouseLeave(function(data) {
	console.log('Mouse leave from: "' + this.text + '"');
});
```
***

# onHudUpdate
```javascript
onHudUpdate ( worldHud | worldHudName target = null, Function callback )
```

> Событие обновления HUD

**Аргументы** 

* **callback**: Функция обратного вызова

**Необязательные аргументы**

* **target**: HUD события

**Пример**

```javascript
onHudUpdate(score, function(data) {
	console.log(this.name + ' updated');
});
```