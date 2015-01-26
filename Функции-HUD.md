# createHud
```javascript
worldHud createHud ( String text = "", Object property = null )
```

_Создает новый HUD_

**Необязательные аргументы** 

* **text**: Текст HUD
* **property**: Массив свойств HUD

**Пример**

```javascript
var winHud = createHud('Win step 1', {
	position: { 
		x: 10, 
		y: 24
	},
	color: '#fff'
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

# setText
```javascript
worldHud setText ( String text )
```

_Устанавливает текст HUD_

**Аргументы** 

* **text**: Текст HUD

**Пример**

```javascript
winHud.setText('Win step 2');
```

***

# set
```javascript
worldHud set ( Object property )
```

_Устанавливает свойства HUD_

**Аргументы** 

* **property**: Изменяемые свойства

**Пример**

```javascript
winHud.set({
	color: '#FF8400',
	bold: true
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