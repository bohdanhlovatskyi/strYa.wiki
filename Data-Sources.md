# Data Sources
Наше дослідження має на меті як і допомогти людині з аналізом її постави, так і проінформувати про важливість збереження здоров’я спини в сучасному світі. Таким чином формуються два основні джерела даних: інформація отримана із датчиків, що забезпечить чіткий аналіз здоров'я спини користувача, та наявні у вільному доступі датасети та api, що дозволять сформувати висновки про користь продукту для користувача.

Також, допоки не  буде створено власних датасетів, доцільно скористатись вже готовими (дещо інші, адже готувались для аналізу нейронною мережею): https://github.com/pkmandke/Human-Posture-Dataset

#### Виміри датчиків
* Трьохосьові виміри акселерометра в м/с^2
* Трьохосьові виміри гіроскопа в рад/с
* Трьохосьові виміри магнетометра в нанотеслах.

Оскільки кожен із датчиків має завелику похибку, щоб використовуватись самостійно, доцільно буде використовувати фільтр Меджвіка (https://github.com/arduino-libraries/MadgwickAHRS). Фільтр дозволяє уникнути так званого gyroscope drift, компенсуючи похибку вимірами, отриманими із акселерометра та гіроскопа.

**Аналіз датасетів, що відповідають певним положенням, які ми створимо, дозволять здійснювати хорошу аналітику якості постави користувача.**

## Приклад отримання інформації:
```
port = serial.Serial('/dev/cu.usbserial-14120', 9600)
madgwick_obj = ahrs.filters.Madgwick()
Q = np.array([1., 0., 0., 0.])


def process_raw_data(line: str, sep: str='//') -> np.array:
    # converts a given line from byte-string to str, removes some junk from it and splits by sep
    line = line.decode('utf-8').rstrip('\r\n').split(sep)

    return np.array([__float_iter(subline) for subline in line])


def __float_iter(num_str: str, sep: str = '/') -> List[float]:
    '''
    Converts string such as 123/123/123 into list of floats by sep
    '''

    out = []
    for char in num_str.split(sep):
        try:
            char = float(char)
        except ValueError:
            continue
        else:
            out.append(char)

    return np.array(out)
```

Онолевлення значення кватерніона, що визначає положенян тіла в просторі.
```
while True: # gets n measurments (can be replaces with while True loop)
        data = process_raw_data(port.readline())
        Q = madgwick_obj.updateMARG(Q, gyr=data[2], acc=data[0], mag=data[1])
```
## Приклад можливої аналітики
Візуалізація того, що людина зігнулась, взятий із показників гіроскопа.

<img src="https://github.com/bohdanhlovatskyi/strYa/blob/main/wiki/visualisation_example.png" width="500" height="350" />

## api/public datasets
TODO

## Приклад використання: