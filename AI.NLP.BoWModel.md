_Пространство имен:_ 
### AI.NLP
Имя класса:
### BoWModel
Описание класса:
 🔢   Bag-of-Words модель  🔢 


## Конструкторы:   
   
   
   
* BoWModel(System.String string)       
Описание:  Bag-of-Words модель    
Параметр:      
Имя параметра: string


## Методы:   
   
   
   
* GetVector(System.String text)       
Описание:  Получение вектора из текста    
Параметр:      
Имя параметра: text   
Описание параметра:    
   
   
   
* ModelGen(System.String string, System.String string, System.Boolean boolean)       
Описание:  Генерация модели    
Параметры:      
Имя параметра: string   
Имя параметра: string   
Имя параметра: boolean


## Свойства:   

  * isStop   
  Описание:  Анализируются ли стоп слова    

  * isDig   
  Описание:  Пропускаются ли числа    

  * IsNormalise   
  Описание:  Происходит ли нормализация вектора 


## Поля:   

  * vector   
  Описание:  Вектор, в котором все 0 кроме позиции слова    

  * Len   
  Описание:  Длинна вектора/словаря   
   
--- 
  
Сентимент анализ на базе Bag-of-Words и нейросети.   
   
![Позитив](https://github.com/zaharPonimash/Img/blob/master/AIFrNet/NLP/sentim.jpg)
![Негатив](https://github.com/zaharPonimash/Img/blob/master/AIFrNet/NLP/sentim_1.jpg)

