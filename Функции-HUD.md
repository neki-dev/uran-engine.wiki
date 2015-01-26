# createObject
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

# selectObjects
```javascript
Array selectObjects ( String name )
```

_Возвращает массив объектов с указанным именем_

**Аргументы** 

* **name**: Название объекта

**Пример**

```javascript
var objects = selectObjects('Asteroid');
```

***

# destroy
```javascript
void destroy ( )
```

_Удаляет указанный объект_

**Пример**

```javascript
player.destroy();
```

***

# has
```javascript
Boolean has ( )
```

_Проверяет наличие указанного объекта_

**Пример**

```javascript
if(player.has()) {
	console.log('Player there');
}
```

***

# set
```javascript
worldObject set ( Object property )
```

_Устанавливает свойства объекта_

**Аргументы** 

* **property**: Изменяемые свойства

**Пример**

```javascript
player.set({
	size: {
		width: 40,
		height: 40
	},
	sprite: 'player.png'
});
```

***

# get
```javascript
mix get ( String property )
```

_Получает свойство объекта_

**Аргументы** 

* **property**: Название свойства

**Пример**

```javascript
var health = player.get('health');
```

***

# isVisible
```javascript
Boolean isVisible ( )
```

_Проверяет видимость объекта в игровом мире_

**Пример**

```javascript
var visible = player.isVisible();
```

***

# giveDamage
```javascript
worldObject giveDamage ( worldObject forward = null, Number damage )
```

_Наносит урон объекту_

**Аргументы** 

* **damage**: Количество урона

**Необязательные аргументы** 

* **forward**: Объект, нанесший урон

**Пример**

```javascript
var fire = createObject('Fire');
player.giveDamage(fire, 50);
```

***

# setData
```javascript
worldObject setData ( String key, mix value = null )
```

_Устанавливает значение внешнего свойства_

**Аргументы** 

* **key**: Ключ свойства

**Необязательные аргументы** 

* **value**: Значение свойства (при отсутствии значение ключ свойства удаляется)

**Пример**

```javascript
player.setData('level', 1337);
```

***

# getData
```javascript
mix getData ( String key )
```

_Получает значение внешнего свойства_

**Аргументы** 

* **key**: Ключ свойства

**Пример**

```javascript
var level = player.getData('level');
```

***

# clone
```javascript
worldObject clone ( )
```

_Создает клон объекта_

**Пример**

```javascript
var playerTwo = player.clone();
```

***

# move
```javascript
worldObject move ( Number angle )
```

_Передвигает объект по заданному углу_

**Аргументы** 

* **angle**: Угол движения

**Пример**

```javascript
player.move(90);
```

***

# moveTo
```javascript
worldObject moveTo ( Number x, Number y )
```

_Передвигает объект по координатам_

**Аргументы** 

* **x**: Координата X
* **y**: Координата Y

**Пример**

```javascript
player.moveTo(300, 50);
```

***

# animate
```javascript
worldObject animate ( String sprite, Number frames, Number pause = 5, Boolean infinity = false )
```

_Устанавливает анимацию объекту_

**Аргументы** 

* **sprite**: Спрайт анимации
* **frames**: Количество кадров

**Необязательные аргументы** 

* **pause**: Задержка между обновлением кадров
* **infinity**: Режим бесконечности анимации

**Пример**

```javascript
player.animate('death.png', 5, 2);
```