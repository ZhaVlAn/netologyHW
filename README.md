# netologyHW
homework

Задача 2
<img width="1263" height="622" alt="image" src="https://github.com/user-attachments/assets/54397f01-f7bf-49be-893f-3298c67c6fff" />

<img width="1266" height="789" alt="image" src="https://github.com/user-attachments/assets/d31c8f88-87e3-45cf-8a2e-1b88db4a551e" />


Задача 3 пункт 3:
Выполните docker ps -a и объясните своими словами почему контейнер остановился.

Ответ:
Контейнер остановился из-за того, что я прервал соединение с ним. Он воспринял signal 2 (SIGINT) как завершение работы корневого процесса. Из-за отсутсвия процессов docker перевел контейнер в Exited
