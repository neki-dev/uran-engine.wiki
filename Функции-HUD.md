# createHud
```javascript
Object createHud ( Object property = null )
```

> Создает новый HUD

**Необязательные аргументы** 

* **property**: Массив свойств HUD

**Пример**

```javascript
var winHud = createHud({
	text: 'Win step 1',
	position: { 
		x: 10, 
		y: 24
	},
	textColor: '#eee'
});
```

***

# selectHud
```javascript
Array selectHud ( String name = null )
```

> Возвращает массив HUD с указанным именем

**Необязательные аргументы** 

* **name**: Название HUD

**Пример**

```javascript
var hud = selectHud('Submit');
```

***

# destroy
```javascript
void destroy ( )
```

> Удаляет указанный HUD

**Пример**

```javascript
winHud.destroy();
```

***

# set
```javascript
void set ( Object property )
```

> Устанавливает свойства HUD

**Аргументы** 

* **property**: Изменяемые свойства

**Пример**

```javascript
winHud.set({
	textColor: '#FF8400',
	textStyle: 'bold'
});
```

***

# get
```javascript
Mix get ( String property )
```

> Получает свойство HUD

**Аргументы** 

* **property**: Название свойства

**Пример**

```javascript
var color = winHud.get('color');
```

***

# isLocated
```javascript
Boolean isLocated ( Number x, Number y )
```

> Проверяет вхождение HUD в указанные координаты

**Аргументы** 

* **x**: Координата X
* **y**: Координата Y 

**Пример**

```javascript
if(winHud.isLocated(100, 100)) {
	console.log('Position (100; 100) in HUD');
}
```

***

# onMap
```javascript
Boolean onMap ( )
```

> Проверяет нахождение HUD в пределах карты

**Пример**

```javascript
if(!winHud.onMap()) {
	console.log('HUD leave from map');
}
```

***

# isRender
```javascript
Boolean isRender ( )
```

> Проверяет отображение HUD на экране

**Пример**

```javascript
if(winHud.isRender()) {
	console.log('HUD is render');
}
```

***

# clone
```javascript
Object clone ( )
```

> Создает клон объекта

**Пример**

```javascript
var playerTwo = player.clone();
```