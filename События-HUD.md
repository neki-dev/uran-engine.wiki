

# onHudClicked
```javascript
onHudClicked ( worldHud target = null, Function callback )
```

_Событие клика по HUD_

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

# onHudMouseEnter
```javascript
onHudMouseEnter ( worldHud target = null, Function callback )
```

_Событие входа мышки в HUD_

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

# onHudMouseLeave
```javascript
onHudMouseLeave ( worldHud target = null, Function callback )
```

_Событие выхода мышки из HUD_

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