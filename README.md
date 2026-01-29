# DO11_AdvK8s (РЕШЕНИЕ)

## Part 1. Развертывание собственного кластера k3s

Задание

1. Получить набор виртуальных машин для кластера.

![alt text](images/0.png)

Поднимаем 3 виртуальные машины и проверяем состояние

2. Установить k3s на всех трех машинах. При установке не использовать стандартный Ingress Controller при помощи флага --disable=traefik.

![alt text](images/1.png)

Устанавливаем k3s на master01 с флагом --disable=traefik

![alt text](images/2.png)

token на master01, который нужен для подключение узлов к кластеру

3. Выполнить подключение узлов к кластеру, используя команду k3s server и флаги --token и --server для рабочих узлов и мастера соответственно. Когда k3s установлен, можно использовать переменную окружения NODE_TOKEN.

![alt text](images/3.png)

Устанавливаем k3s на worker01 c подключениеv узла к кластеру

![alt text](images/4.png)

Устанавливаем k3s на worker02 c подключениеv узла к кластеру

![alt text](images/5.png)

Все узлы подключены к кластеру

4. Установить Ingress Controller Nginx вместо стандартного. 

![alt text](images/7.png)
![alt text](images/8.png)

Файл конфигурации Kubernetes, в котором описан ресурс типа Ingress.

Ingress Controller принимает внешний трафик и раздаёт по нужным сервисам.

![alt text](images/6.png)

Запускаем конфигурационный файл и проверяем

5. Получить доменное имя и сконфигурировать внутри кластера утилиту cert-manager, которая должна генерировать wildcard-сертификат для полученного домена.

Используем бесплатный сервис **nip.io**. Для нашего master01-узла с IP `192.168.56.10` домен будет: *.192-168-56-10.nip.io , например: myapp.192-168-56-10.nip.io

![alt text](images/11.png)

Конфигурационный файл cert-manager.yaml,

![alt text](images/11-1.png)

который нужен, чтобы сгенерировать wildcard-сертификат для домена

![alt text](images/12.png)

Проверяем, появился секрет и сертификат создан

wildcard- это SSL/TLS-сертификат, который защищает домен и целую группу поддоменов, при соединении с ними — от прослушивания, подмены и подделки. Если, например, он выдан для *.example.com, то работает для  поддомена api.example.com, admin.example.com, booking.example.com и т.д.

6. Создать ресурс Ingress для своего личного домена и настроить его для использования контроллера nginx ingress и полученного сертификата.

![alt text](images/9.png)

Создаём ресурс Ingress для личного домена myapp.192-168-56-10.nip.io

![alt text](images/10.png)

Применяем и проверяем:
- Личный домен: `myapp.192-168-56-10.nip.io`  
- Ingress Controller: `nginx` (через `ingressClassName: nginx`)  
- TLS-сертификат: `wildcard-nip-tls`, выданный cert-manager для `*.192-168-56-10.nip.io`

7. Создать PV (Persistent Volume) для базы данных PostgreSQL в манифесте из десятого проекта.

![alt text](images/14.png)

Используем PVC (Persistent Volume Claim) с именем `postgres-pvc`

![alt text](images/13.png)

Редактируем конфигурационный файл postgres.yml из 10-го проекта, добавляя `volumeMounts` и `volumes` в контейнер

![alt text](images/15.png)

Применяем манифест в кластере

![alt text](images/16.png)

PVC уже привязан (`STATUS: Bound`) к динамически созданному тому через StorageClass `local-path`.

PV (и PVC) решают следующую проблему: у нас работает PostgreSQL в Kubernetes. В базе — пользователи, бронирования, платежи... Мы обновляем приложение, Kubernetes пересоздаёт под с PostgreSQL. 

Без PV (Persistent Volume) всё содержимое базы исчезает навсегда.

А с PV (Persistent Volume), когда под с PostgreSQL перезапускается, он снова монтирует тот же PV, все данные остаются на месте и база продолжает работать как ни в чём не бывало.

8. Запустить приложение, описанное в манифесте.

![alt text](images/18.png)

Запускаем приложение

![alt text](images/19.png)

Проверяем - все поды (`STATUS: Running`)

9. Запустить функциональные тесты Postman и удостовериться в работоспособности приложения.

Сервисы работают внутри кластера Kubernetes, следовательно, нужно использовать IP ноды (IP master01 - 192.168.56.10) и порты NodePort, 

session-service имеет тип NodePort на порту 8081

gateway-service имеет тип NodePort на порту 8087

![alt text](images/20.png)
![alt text](images/20-0.png)
![alt text](images/20-0-1.png)

Запускаем функциональные тесты Postman/Newman

![alt text](images/20-1.png)

Доступ по адресу кластера

10. Установить и запустить Prometheus Operator для сбора метрик в системе. Продемонстрировать в отчете результат выполнения команды kubectl get pods -n monitoring.

![alt text](images/21.png)

Создаём конфигурационный файл для Prometheus Operator

![alt text](images/22.png)

Результат выполнения команды kubectl get pods -n monitoring

![alt text](images/23.png)

Результат запуска в браузере









