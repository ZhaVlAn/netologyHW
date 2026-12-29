# netologyHW
homework

Задача 2
<img width="1263" height="622" alt="image" src="https://github.com/user-attachments/assets/54397f01-f7bf-49be-893f-3298c67c6fff" />

<img width="1266" height="789" alt="image" src="https://github.com/user-attachments/assets/d31c8f88-87e3-45cf-8a2e-1b88db4a551e" />


Задача 3 пункт 3:
Выполните docker ps -a и объясните своими словами почему контейнер остановился.

Ответ:
Контейнер остановился из-за того, что я прервал соединение с ним. Он воспринял signal 2 (SIGINT) как завершение работы корневого процесса. Из-за отсутсвия процессов docker перевел контейнер в Exited

<img width="1570" height="788" alt="image" src="https://github.com/user-attachments/assets/261d6b33-9847-442b-9919-78924d8d7b13" />

<img width="1874" height="1315" alt="image" src="https://github.com/user-attachments/assets/fc93fb23-df0f-4931-8797-4239b4aeae76" />

Задача 3 пункт 10:
Проверьте вывод команд: ss -tlpn | grep 127.0.0.1:8080 , docker port custom-nginx-t2, curl http://127.0.0.1:8080. Кратко объясните суть возникшей проблемы.

Проброс портов задаётся при создании контейнера и не следит за тем, какой порт слушает сервис внутри. Nginx переехал на 81, а хост-порт 8080 всё ещё ведёт на порт 80 контейнера — там никто не слушает, поэтому соединение сбрасывается.

<img width="1721" height="649" alt="image" src="https://github.com/user-attachments/assets/20b2d30f-540e-4499-8d82-a7844d0291d7" />


Задача 3 пункт 11:
<img width="1700" height="1631" alt="image" src="https://github.com/user-attachments/assets/0944d484-05fd-4beb-8ba1-860c6d72d8c2" />

<img width="2519" height="1625" alt="image" src="https://github.com/user-attachments/assets/1e401bc7-274c-40ba-9070-e0eb42cc96fe" />

<img width="2519" height="1634" alt="image" src="https://github.com/user-attachments/assets/7dd69629-7932-4316-bc5f-caa34beebc89" />

<img width="952" height="959" alt="image" src="https://github.com/user-attachments/assets/8df2cbe5-279e-4a2c-b0c7-ed44eec746f7" />

Задача 4:
<img width="2056" height="1480" alt="image" src="https://github.com/user-attachments/assets/3f26c298-4a37-4269-98eb-382ed2aee5ad" />

Задача 5 пункт 1:
Какой из файлов был запущен и почему?

Ответ: Compose предпочитает канонический compose.yaml. Поэтому был запущен только сервис portainer из compose.yaml, а не registry из docker-compose.yaml.
<img width="1268" height="1010" alt="image" src="https://github.com/user-attachments/assets/35c66d7a-1c54-4233-8a33-5e528d7480b9" />
