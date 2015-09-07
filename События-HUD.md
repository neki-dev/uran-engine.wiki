# onClickedHud
```javascript
onClickedHud ( worldHud | worldHud.name target = null, Function callback )
```

> Событие клика по HUD

**Аргументы** 

* **callback**: Функция обратного вызова

**Необязательные аргументы**

* **target**: HUD события

**Пример**

```javascript
onClickedHud(function(data) {
	console.log('Clicked on: "' + this.text + '"');
});
```

***

# onMouseEnterHud
```javascript
onMouseEnterHud ( worldHud | worldHud.name target = null, Function callback )
```

> Событие входа мышки в HUD

**Аргументы** 

* **callback**: Функция обратного вызова

**Необязательные аргументы**

* **target**: HUD события

**Пример**

```javascript
onMouseEnterHud(function(data) {
	console.log('Mouse enter to: "' + this.text + '"');
});
```

***

# onMouseLeaveHud
```javascript
onMouseLeaveHud ( worldHud | worldHud.name target = null, Function callback )
```

> Событие выхода мышки из HUD

**Аргументы** 

* **callback**: Функция обратного вызова

**Необязательные аргументы**

* **target**: HUD события

**Пример**

```javascript
onMouseLeaveHud(function(data) {
	console.log('Mouse leave from: "' + this.text + '"');
});
```
***

# onHudUpdate
```javascript
onHudUpdate ( worldHud | worldHud.name target = null, Function callback )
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