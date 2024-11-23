# Список всех элементов
* [Slider](#slider)

## Slider
parent: [Range](#range)

Представляет собой стандартный слайдер, горизонтальную полосу с ползунком.<br/>
<br/>
Примечание: Самые интересные свойства лежат в [Range](#range)

Пример: Ползунок воспроизведения в музыкальном проигрывателе. [Код](https://github.com/space-exodus/space-station-14/blob/master/Content.Client/Audio/Jukebox/JukeboxMenu.xaml#L9)<br/>

### Скриншот:
to do

### События:
| Событие    | Тип                        | Описание |
|------------|----------------------------|----------|
| OnGrabbed  | Action<[Slider](#slider)>? | |
| OnReleased | Action<[Slider](#slider)>? | |

### Свойства:
| Название | Тип   | Описание |
|----------|-------|----------|
| Value    | float | |
| Disabled | bool  | |
| Grabbed  | bool  | |
| ForegroundStyleBoxOverride | [StyleBox](#stylebox)? | |
| BackgroudStyleBoxOverride  | [StyleBox](#stylebox)? | |
| FillStyleBoxOverride       | [StyleBox](#stylebox)? | |
| FillStyleBoxOverride       | [StyleBox](#stylebox)? | |
| GrabberStyleBoxOverride    | [StyleBox](#stylebox)? | |

### Методы:
| Сигнатура | Описание |
|-----------|----------|
| SetValueWithoutEvent(float newValue) | |
