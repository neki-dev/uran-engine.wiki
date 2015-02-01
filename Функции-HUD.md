# createHud
```javascript
worldHud createHud ( Object property = null )
```

_Создает новый HUD_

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

# destroy
```javascript
void destroy ( )
```

_Удаляет указанный HUD_

**Пример**

```javascript
winHud.destroy();
```

***

# set
```javascript
set ( Object property )
```

_Устанавливает свойства HUD_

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
mix get ( String property )
```

_Получает свойство HUD_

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

_Проверяет вхождение HUD в указанные координаты_

**Аргументы** 

* **x**: Координата X
* **y**: Координата Y 

**Пример**

```javascript
if(winHud.isLocated(100, 100)) {
	console.log('Position (100; 100) in HUD');
}
```