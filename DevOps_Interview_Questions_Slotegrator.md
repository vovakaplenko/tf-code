# Вопросы и ответы для собеседования на позицию DevOps Engineer в Slotegrator

## О компании
**Slotegrator** — международная команда специалистов в IGaming-индустрии, разрабатывающая комплексные программные решения для игорного онлайн-бизнеса.

**Локация:** Прага, Будапешт или удаленная работа  
**Формат:** Полный день  
**Требуемый опыт:** 5+ лет

---

## Раздел 1: Контейнеризация и Оркестрация

### 1. Расскажите о вашем опыте работы с Docker и Kubernetes

**Ответ:**
- **Docker:** Имею опыт создания Dockerfile для различных приложений, оптимизации образов (multi-stage builds, минимальные базовые образы alpine/distroless), работы с Docker Compose для локальной разработки
- **Kubernetes:** Управлял production кластерами, настраивал:
  - Deployments, StatefulSets, DaemonSets
  - Services (ClusterIP, NodePort, LoadBalancer)
  - ConfigMaps и Secrets
  - Ingress controllers (Nginx, Traefik)
  - Persistent Volumes и Storage Classes
  - HPA (Horizontal Pod Autoscaler)
  - Network Policies для изоляции
  - RBAC для безопасности

### 2. Что такое Helm и как вы его используете?

**Ответ:**
Helm — это пакетный менеджер для Kubernetes, позволяющий:
- Шаблонизировать манифесты Kubernetes
- Управлять версионированием приложений
- Упрощать развертывание сложных приложений

**Мой опыт:**
- Создание кастомных Helm charts для микросервисов
- Использование values.yaml для разных окружений (dev/staging/prod)
- Работа с Helm hooks для миграций БД
- Управление зависимостями между charts
- Интеграция с CI/CD (GitLab CI, ArgoCD)

**Пример структуры:**
```yaml
Chart.yaml          # Метаданные chart
values.yaml         # Значения по умолчанию
templates/
  deployment.yaml   # Шаблоны K8s ресурсов
  service.yaml
  ingress.yaml
```

### 3. Как обеспечить высокую доступность приложений в Kubernetes?

**Ответ:**
1. **Pod-уровень:**
   - Использование ReplicaSets с несколькими репликами
   - PodDisruptionBudgets для контроля обновлений
   - Liveness и Readiness probes

2. **Node-уровень:**
   - Multi-node кластер (минимум 3 master-ноды)
   - Node affinity и anti-affinity правила
   - Taints и tolerations

3. **Кластер-уровень:**
   - Multi-AZ/Multi-region deployment
   - Managed Kubernetes (EKS, GKE) для HA control plane

4. **Данные:**
   - Replicated storage (Ceph, Longhorn)
   - Регулярные бэкапы (Velero)

---

## Раздел 2: CI/CD

### 4. Опишите ваш опыт работы с GitLab CI

**Ответ:**
Использовал GitLab CI для:
- Автоматизации build, test, deploy pipeline
- Создания multi-stage pipelines (.gitlab-ci.yml)
- Использования GitLab Runners (Docker, Kubernetes executors)
- Работы с переменными окружения и secrets
- Интеграции с Docker Registry
- Автоматического деплоя в K8s

**Пример pipeline:**
```yaml
stages:
  - build
  - test
  - deploy

build:
  stage: build
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
  only:
    - main

test:
  stage: test
  script:
    - pytest tests/

deploy-prod:
  stage: deploy
  script:
    - kubectl apply -f k8s/
  environment:
    name: production
  only:
    - main
```

### 5. Что такое ArgoCD и как он работает?

**Ответ:**
ArgoCD — это декларативный GitOps инструмент для непрерывной доставки в Kubernetes.

**Принципы работы:**
- Git репозиторий как единственный источник истины
- Автоматическая синхронизация желаемого состояния из Git с фактическим состоянием в K8s
- Поддержка Helm, Kustomize, plain YAML

**Преимущества:**
- Визуализация состояния приложений
- Автоматический rollback при проблемах
- Audit trail всех изменений
- Multi-cluster support

**Мой опыт:**
- Настройка ArgoCD для автоматического деплоя из Git
- Создание ApplicationSets для управления множеством приложений
- Интеграция с GitLab CI для автоматического обновления образов
- Использование sync waves для упорядоченного деплоя

### 6. В чем разница между ArgoCD и Flux?

**Ответ:**
| Аспект | ArgoCD | Flux |
|--------|---------|------|
| UI | Имеет веб-интерфейс | CLI-ориентирован (Flux v2) |
| Архитектура | Централизованный контроллер | Набор микросервисов |
| Управление | Декларативное + UI | Полностью декларативное |
| Multi-tenancy | Встроенная поддержка | Требует настройки |
| Image automation | Требует дополнительных инструментов | Встроенная (image-reflector-controller) |

Оба инструмента отличные, выбор зависит от требований проекта.

---

## Раздел 3: Мониторинг и Логирование

### 7. Опишите настройку стека мониторинга Prometheus + Grafana

**Ответ:**
**Prometheus:**
- Time-series БД для метрик
- Pull-модель сбора метрик
- Настройка через prometheus.yaml (scrape configs, targets)
- ServiceMonitors в K8s для автоматического обнаружения

**Grafana:**
- Визуализация метрик из Prometheus
- Создание dashboards (использую готовые + кастомные)
- Настройка alerts с интеграцией в Slack/PagerDuty/Opsgenie
- Использование переменных для гибких dashboards

**Компоненты мониторинга:**
- Node Exporter — метрики серверов
- Blackbox Exporter — проверка доступности
- kube-state-metrics — метрики K8s объектов
- Application metrics — custom metrics из приложений

**Важные метрики:**
- CPU, Memory, Disk I/O
- Request rate, error rate, duration (RED)
- Saturation metrics

### 8. Что такое Victoria Metrics и когда его использовать?

**Ответ:**
Victoria Metrics — это высокопроизводительная time-series база данных, совместимая с Prometheus.

**Преимущества:**
- **Производительность:** до 20x быстрее Prometheus
- **Экономия ресурсов:** меньше потребление RAM и CPU
- **Сжатие данных:** лучшее сжатие, экономия дискового пространства
- **Долгосрочное хранение:** оптимизирована для long-term storage
- **Обратная совместимость:** полностью совместима с Prometheus query API

**Когда использовать:**
- Большой объем метрик (high cardinality)
- Долгосрочное хранение (>1 года)
- Ограниченные ресурсы
- Multi-tenancy окружения

### 9. Расскажите о ELK Stack

**Ответ:**
ELK Stack = Elasticsearch + Logstash + Kibana (сейчас часто +Filebeat/Fluentd)

**Elasticsearch:**
- Распределенная поисковая система и аналитическая БД
- Хранение и индексация логов
- Настройка index lifecycle policies для ротации

**Logstash/Filebeat:**
- Сбор и парсинг логов
- Фильтрация и трансформация данных
- Logstash — тяжелый, но гибкий
- Filebeat — легковесный shipper

**Kibana:**
- Визуализация и поиск по логам
- Создание dashboards
- Alerting на основе логов

**Альтернативы:**
- Loki (от Grafana Labs) — более легковесное решение
- Fluentd/Fluent Bit вместо Logstash

### 10. Как настроить алертинг в production среде?

**Ответ:**
**1. Определение критичных метрик:**
- Availability (uptime)
- Latency (response time)
- Error rate
- Saturation (resource usage)

**2. Инструменты:**
- Prometheus Alertmanager
- Grafana Alerts
- Opsgenie для эскалации

**3. Правила алертов:**
```yaml
groups:
  - name: application
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
        for: 5m
        annotations:
          summary: "High error rate detected"
        labels:
          severity: critical
```

**4. Каналы уведомлений:**
- Slack для команды
- PagerDuty/Opsgenie для on-call инженеров
- Email для некритичных алертов

**5. Best practices:**
- Избегать alert fatigue (слишком много алертов)
- Использовать severity levels (warning, critical)
- Документировать runbooks для каждого алерта
- Регулярный review и tuning правил

---

## Раздел 4: Инфраструктура и Сети

### 11. Опишите ваш опыт работы с виртуализацией (Proxmox VE, QEMU/KVM)

**Ответ:**
**Proxmox VE:**
- Управление виртуальными машинами и контейнерами (LXC)
- Настройка кластеров для высокой доступности
- Миграция VM между нодами (live migration)
- Управление хранилищем (ZFS, Ceph)
- Резервное копирование и восстановление

**QEMU/KVM:**
- Создание и управление VM через virsh/libvirt
- Настройка сетевых интерфейсов (bridges, VLANs)
- CPU и memory pinning для производительности
- Использование virt-manager для графического управления

**Практический опыт:**
- Миграция с bare-metal на виртуализацию
- Оптимизация производительности VM
- Настройка HA кластеров
- Автоматизация создания VM через Terraform/Ansible

### 12. Как работает балансировка нагрузки и какие типы балансировщиков вы использовали?

**Ответ:**
**Типы балансировки:**

**1. L4 (Transport Layer):**
- Работает на уровне TCP/UDP
- Быстрый, но менее гибкий
- Примеры: HAProxy (TCP mode), IPVS, LVS

**2. L7 (Application Layer):**
- Работает на уровне HTTP/HTTPS
- Может маршрутизировать по path, headers, cookies
- Примеры: Nginx, HAProxy (HTTP mode), Traefik

**Алгоритмы:**
- Round Robin — по очереди
- Least Connections — на сервер с меньшим числом соединений
- IP Hash — один клиент всегда на один сервер
- Weighted — с учетом приоритетов

**Опыт:**
- Настройка Nginx как reverse proxy и load balancer
- HAProxy для TCP и HTTP балансировки
- Kubernetes Services (ClusterIP, LoadBalancer)
- Cloud load balancers (AWS ALB/NLB, GCP Load Balancer)

**Пример Nginx конфигурации:**
```nginx
upstream backend {
    least_conn;
    server backend1.example.com:8080 weight=3;
    server backend2.example.com:8080 weight=2;
    server backend3.example.com:8080 backup;
}

server {
    listen 80;
    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### 13. Как защититься от DDoS атак?

**Ответ:**
**Многоуровневая защита:**

**1. Сетевой уровень:**
- Использование CDN (Cloudflare, Akamai)
- Rate limiting на firewall
- IP blacklisting для известных источников атак
- Anycast для распределения трафика

**2. Application уровень:**
- Rate limiting в Nginx/HAProxy
- CAPTCHA для подозрительного трафика
- Web Application Firewall (WAF)

**3. Инфраструктура:**
- Auto-scaling для поглощения нагрузки
- Разделение статики и динамики
- Кэширование (Varnish, Redis)

**4. Мониторинг:**
- Алерты на аномальный трафик
- Анализ логов в реальном времени
- Геоблокирование при необходимости

**Пример Nginx rate limiting:**
```nginx
limit_req_zone $binary_remote_addr zone=one:10m rate=10r/s;

server {
    location /api/ {
        limit_req zone=one burst=20 nodelay;
        proxy_pass http://backend;
    }
}
```

### 14. Объясните разницу между L2 и L3 сетями

**Ответ:**
**L2 (Data Link Layer):**
- Работает с MAC-адресами
- Коммутация (switching) внутри одной сети
- Протоколы: Ethernet, ARP, VLAN
- Broadcast domain
- Не проходит через роутеры

**L3 (Network Layer):**
- Работает с IP-адресами
- Маршрутизация (routing) между сетями
- Протоколы: IP, ICMP, OSPF, BGP
- Проходит через роутеры
- Логическая адресация

**Практическое применение:**
- L2 VLANs для изоляции трафика внутри дата-центра
- L3 routing для соединения между локациями
- VXLAN для overlay сетей поверх L3

### 15. Опишите настройку VPN (WireGuard, OpenVPN, IPSec)

**Ответ:**
**WireGuard:**
- Современный, быстрый, простой в настройке
- Меньше кода = меньше уязвимостей
- Отличная производительность
- Конфигурация через простые конфиг-файлы

**OpenVPN:**
- Зрелое решение, широко поддерживается
- TCP и UDP режимы
- Более сложная конфигурация
- Хорошо для обхода firewall

**IPSec:**
- Стандартный протокол для site-to-site VPN
- Встроенная поддержка в большинстве роутеров
- IKEv2 для mobile clients
- Сложнее в debug

**Мой выбор:**
- WireGuard для новых проектов (простота + производительность)
- OpenVPN для legacy систем или специальных требований
- IPSec для site-to-site между офисами

**Пример WireGuard конфига:**
```ini
[Interface]
Address = 10.0.0.1/24
PrivateKey = <server-private-key>
ListenPort = 51820

[Peer]
PublicKey = <client-public-key>
AllowedIPs = 10.0.0.2/32
```

### 16. Как работает DNS и какие типы записей существуют?

**Ответ:**
**Принцип работы:**
1. Client запрашивает доменное имя
2. Recursive resolver проверяет кэш
3. Если нет в кэше, идет запрос к Root servers
4. Затем к TLD servers (.com, .org)
5. Затем к Authoritative nameservers домена
6. Ответ возвращается клиенту и кэшируется (TTL)

**Основные типы записей:**
- **A** — IPv4 адрес (example.com → 1.2.3.4)
- **AAAA** — IPv6 адрес
- **CNAME** — алиас на другой домен (www → example.com)
- **MX** — mail servers (с приоритетами)
- **TXT** — текстовая информация (SPF, DKIM, verification)
- **NS** — nameservers для делегирования
- **SOA** — Start of Authority (метаданные зоны)
- **PTR** — обратная зона (IP → домен)
- **SRV** — service records (для специфичных сервисов)

**Практический опыт:**
- Настройка DNS зон (BIND, PowerDNS)
- Миграция DNS между провайдерами
- Настройка DNS для Kubernetes (External-DNS)
- Troubleshooting с помощью dig, nslookup, host

---

## Раздел 5: Infrastructure as Code (IaC)

### 17. Опишите ваш опыт работы с Terraform

**Ответ:**
Terraform — декларативный IaC инструмент для управления инфраструктурой.

**Мой опыт:**
- Создание модулей для переиспользования
- Управление state в S3 с DynamoDB locking
- Workspaces для разных окружений
- Использование data sources и outputs
- Интеграция в CI/CD pipeline

**Структура проекта:**
```
terraform/
  ├── modules/
  │   ├── vpc/
  │   ├── eks/
  │   └── rds/
  ├── environments/
  │   ├── dev/
  │   ├── staging/
  │   └── prod/
  └── shared/
```

**Best practices:**
- Использование версионирования providers
- Remote state для команды
- Terraform plan перед apply
- tfstate не в Git
- Использование terraform fmt и validate

**Пример модуля:**
```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = merge(
    var.common_tags,
    {
      Name = "${var.project}-web"
    }
  )
}

output "instance_ip" {
  value = aws_instance.web.public_ip
}
```

### 18. Что такое Terragrunt и зачем он нужен?

**Ответ:**
Terragrunt — это обертка над Terraform для решения некоторых проблем:

**Проблемы Terraform:**
- Дублирование конфигурации backend между окружениями
- Отсутствие встроенного управления зависимостями между модулями
- Сложность поддержки DRY принципа

**Решения Terragrunt:**
- **DRY конфигурация:** единый terragrunt.hcl для backend
- **Зависимости:** явное определение dependencies между модулями
- **Автоматическая инициализация:** auto-init backend
- **Hooks:** pre/post команды для валидации
- **Mock outputs:** для тестирования

**Пример terragrunt.hcl:**
```hcl
include "root" {
  path = find_in_parent_folders()
}

terraform {
  source = "../../modules//vpc"
}

inputs = {
  vpc_cidr = "10.0.0.0/16"
  environment = "prod"
}

dependencies {
  paths = ["../kms"]
}
```

### 19. Ansible vs Terraform: когда что использовать?

**Ответ:**
**Terraform:**
- **Назначение:** Provisioning инфраструктуры
- **Подход:** Декларативный, immutable infrastructure
- **Область:** Cloud resources (VMs, networks, storage)
- **State:** Tracking через state file
- **Использую для:** Создание VPC, EC2, RDS, EKS кластеров

**Ansible:**
- **Назначение:** Configuration management
- **Подход:** Процедурный, mutable infrastructure
- **Область:** Настройка ОС, установка пакетов, деплой приложений
- **State:** Idempotent, но без tracking
- **Использую для:** Настройка серверов, деплой конфигов, оркестрация

**В идеале:**
1. Terraform — создает инфраструктуру (servers, networks)
2. Ansible — настраивает созданные сервера (packages, configs)
3. Kubernetes — для оркестрации контейнеров

### 20. Напишите Ansible playbook для установки Nginx

**Ответ:**
```yaml
---
- name: Install and configure Nginx
  hosts: webservers
  become: yes
  
  vars:
    nginx_port: 80
    document_root: /var/www/html
  
  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600
      when: ansible_os_family == "Debian"
    
    - name: Install Nginx
      apt:
        name: nginx
        state: present
      notify: restart nginx
    
    - name: Create document root
      file:
        path: "{{ document_root }}"
        state: directory
        owner: www-data
        group: www-data
        mode: '0755'
    
    - name: Copy nginx configuration
      template:
        src: templates/nginx.conf.j2
        dest: /etc/nginx/sites-available/default
      notify: reload nginx
    
    - name: Ensure Nginx is started and enabled
      systemd:
        name: nginx
        state: started
        enabled: yes
    
    - name: Open firewall port
      ufw:
        rule: allow
        port: "{{ nginx_port }}"
        proto: tcp
  
  handlers:
    - name: restart nginx
      systemd:
        name: nginx
        state: restarted
    
    - name: reload nginx
      systemd:
        name: nginx
        state: reloaded
```

---

## Раздел 6: Базы данных и Data Stores

### 21. Опишите настройку высокой доступности для PostgreSQL

**Ответ:**
**Варианты HA для PostgreSQL:**

**1. Streaming Replication + Patroni:**
- Patroni управляет кластером (leader election, failover)
- Использует etcd/Consul/Zookeeper для consensus
- HAProxy для роутинга подключений
- Автоматический failover за секунды

**2. Pgpool-II:**
- Connection pooling
- Load balancing для read queries
- Automatic failover
- Query caching

**3. Managed solutions:**
- AWS RDS Multi-AZ
- GCP Cloud SQL HA
- Azure Database for PostgreSQL

**Моя конфигурация:**
```yaml
# Patroni конфигурация
scope: postgres-cluster
name: postgres-node1

restapi:
  listen: 0.0.0.0:8008
  connect_address: node1:8008

etcd:
  hosts: etcd1:2379,etcd2:2379,etcd3:2379

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    
postgresql:
  listen: 0.0.0.0:5432
  connect_address: node1:5432
  data_dir: /var/lib/postgresql/14/main
  parameters:
    max_connections: 200
    shared_buffers: 4GB
    effective_cache_size: 12GB
```

**Резервное копирование:**
- pgBackRest для инкрементальных бэкапов
- WAL archiving на S3
- Point-in-time recovery (PITR)

### 22. Redis: режимы работы и use cases

**Ответ:**
**Режимы работы:**

**1. Standalone:**
- Простейший режим, один экземпляр
- Для dev окружений или некритичных данных

**2. Master-Replica:**
- Асинхронная репликация
- Read scaling (читаем с реплик)
- Ручной failover

**3. Redis Sentinel:**
- Автоматический failover
- Мониторинг и оповещения
- Service discovery

**4. Redis Cluster:**
- Sharding данных (16384 slots)
- Горизонтальное масштабирование
- Автоматическая репликация и failover
- Для больших датасетов

**Use cases:**
- **Кэширование:** Session storage, query results
- **Pub/Sub:** Real-time messaging
- **Leaderboards:** Sorted sets для рейтингов
- **Rate limiting:** Счетчики с TTL
- **Queues:** List data structure для задач
- **Distributed locks:** С использованием RedLock

**Мониторинг:**
- Redis Exporter для Prometheus
- Важные метрики: evicted_keys, hit_rate, mem_fragmentation_ratio

### 23. Kafka vs RabbitMQ: различия и применение

**Ответ:**
**Apache Kafka:**
- **Архитектура:** Distributed log
- **Модель:** Pub-Sub с retention
- **Performance:** Очень высокая пропускная способность
- **Гарантии:** At-least-once (можно exactly-once)
- **Use cases:** Event streaming, log aggregation, data pipelines
- **Retention:** Сообщения хранятся (configurable)
- **Scaling:** Партиционирование топиков

**RabbitMQ:**
- **Архитектура:** Message broker
- **Модель:** Multiple patterns (pub-sub, routing, RPC)
- **Performance:** Хорошая, но ниже Kafka
- **Гарантии:** At-most-once, at-least-once, exactly-once
- **Use cases:** Task queues, RPC, микросервисы
- **Retention:** Сообщения удаляются после доставки
- **Scaling:** Clustering, federation

**Когда что использовать:**
- **Kafka:** Big data, analytics, event sourcing, высокая нагрузка
- **RabbitMQ:** Традиционные messaging задачи, complex routing, RPC

**Мой опыт:**
- Kafka для event streaming между микросервисами
- RabbitMQ для task queues и асинхронных операций
- Настройка Kafka кластеров с Zookeeper (теперь KRaft)
- Мониторинг через JMX exporters

### 24. MongoDB: репликация и sharding

**Ответ:**
**Replica Sets:**
- Группа MongoDB инстансов с одинаковыми данными
- Автоматический failover (election)
- Состав: Primary (записи) + Secondary (репликация) + Arbiter (опционально)
- Read preference: primary, secondary, primaryPreferred

**Sharding:**
- Горизонтальное масштабирование
- Данные распределяются по shard key
- Компоненты:
  - **Shards:** Хранят данные (каждый shard — replica set)
  - **Config servers:** Метаданные кластера
  - **Mongos routers:** Query routers для клиентов

**Выбор shard key:**
- Важнейшее решение для производительности
- Должен обеспечить равномерное распределение
- Cardinality, frequency, monotonicity
- Пример: user_id лучше чем timestamp

**Мониторинг:**
- MongoDB Exporter для Prometheus
- Метрики: operations/sec, connections, replication lag
- Slow query profiling

### 25. ClickHouse: особенности и применение

**Ответ:**
**ClickHouse** — колоночная СУБД для OLAP (аналитики).

**Особенности:**
- **Производительность:** Очень быстрая на больших объемах
- **Compression:** Отличное сжатие данных
- **MergeTree engine:** Основной движок таблиц
- **Distributed queries:** Шардирование и репликация
- **SQL support:** Знакомый синтаксис

**Use cases:**
- Веб-аналитика (metrics, events)
- Логи и мониторинг
- Финансовая отчетность
- Time-series данные
- Real-time analytics

**Пример создания таблицы:**
```sql
CREATE TABLE events (
    event_date Date,
    event_time DateTime,
    user_id UInt32,
    event_type String,
    value Float64
) ENGINE = MergeTree()
PARTITION BY toYYYYMM(event_date)
ORDER BY (event_date, event_time, user_id);
```

**Репликация:**
```sql
ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/events', '{replica}')
```

**Sharding через Distributed table:**
```sql
CREATE TABLE events_distributed AS events
ENGINE = Distributed(cluster_name, database, events, rand());
```

**Интеграция:**
- Vector/Fluentd для отправки логов
- Grafana для визуализации
- Superset/Metabase для BI

---

## Раздел 7: Безопасность

### 26. Как обеспечить безопасность Kubernetes кластера?

**Ответ:**
**1. RBAC (Role-Based Access Control):**
- Минимальные привилегии для каждого service account
- Использование Roles и ClusterRoles
- Регулярный аудит прав доступа

**2. Network Policies:**
- Изоляция pod-to-pod трафика
- Default deny all, затем разрешаем необходимое
- Использование Calico/Cilium для advanced policies

**3. Pod Security:**
- Pod Security Standards (restricted, baseline, privileged)
- Запрет privileged containers без необходимости
- Read-only root filesystem
- Non-root users
- Resource limits (CPU, memory)

**4. Secrets Management:**
- Sealed Secrets или External Secrets Operator
- Интеграция с Vault для sensitive data
- Encryption at rest для etcd

**5. Image Security:**
- Использование trusted registries
- Image scanning (Trivy, Clair)
- Запрет latest tag в продакшене
- Image pull policies

**6. Runtime Security:**
- Falco для runtime threat detection
- Регулярные CVE scans
- Security contexts для pods

**7. API Server Security:**
- TLS для всех соединений
- Authentication (OIDC, client certificates)
- Audit logging
- API rate limiting

### 27. Как управлять секретами в production?

**Ответ:**
**Инструменты:**

**1. HashiCorp Vault:**
- Централизованное хранилище секретов
- Dynamic secrets (генерация на лету)
- Encryption as a Service
- Audit logging
- Интеграция с K8s через sidecar или CSI driver

**2. AWS Secrets Manager / Parameter Store:**
- Managed service
- Ротация секретов
- Интеграция с RDS
- Fine-grained IAM permissions

**3. Sealed Secrets (K8s):**
- Шифрование секретов для хранения в Git
- Controller расшифровывает в кластере
- GitOps friendly

**4. External Secrets Operator:**
- Синхронизация из внешних систем (Vault, AWS, GCP)
- Автоматическое обновление

**Best practices:**
- Никогда не коммитить секреты в Git
- Использовать разные секреты для разных окружений
- Регулярная ротация
- Минимальная область видимости
- Audit logging всех доступов
- Encryption at rest и in transit

**Пример с Vault:**
```bash
# Запись секрета
vault kv put secret/myapp/db password=supersecret

# Чтение в приложении через sidecar
vault agent -config=agent-config.hcl
```

### 28. IPTables: основные цепочки и правила

**Ответ:**
**Основные таблицы:**
- **filter** — фильтрация пакетов (по умолчанию)
- **nat** — Network Address Translation
- **mangle** — модификация пакетов
- **raw** — исключения из connection tracking

**Цепочки (chains):**
- **INPUT** — входящие пакеты для локальной системы
- **OUTPUT** — исходящие пакеты от локальной системы
- **FORWARD** — транзитные пакеты (routing)
- **PREROUTING** — изменение до routing decision
- **POSTROUTING** — изменение после routing decision

**Targets:**
- **ACCEPT** — пропустить
- **DROP** — отбросить (без уведомления)
- **REJECT** — отклонить (с ICMP ответом)
- **LOG** — логировать
- **DNAT/SNAT** — NAT преобразования

**Примеры правил:**
```bash
# Разрешить SSH
iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Разрешить established соединения
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# Разрешить loopback
iptables -A INPUT -i lo -j ACCEPT

# DNAT (port forwarding)
iptables -t nat -A PREROUTING -p tcp --dport 80 -j DNAT --to-destination 192.168.1.10:8080

# SNAT (masquerading)
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

# Rate limiting (защита от DDoS)
iptables -A INPUT -p tcp --dport 80 -m limit --limit 25/minute --limit-burst 100 -j ACCEPT

# Блокировка IP
iptables -A INPUT -s 1.2.3.4 -j DROP

# Default policies
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT
```

**Сохранение правил:**
```bash
# Debian/Ubuntu
iptables-save > /etc/iptables/rules.v4

# Или через iptables-persistent
apt-get install iptables-persistent
```

---

## Раздел 8: Автоматизация и Scripting

### 29. Напишите Python скрипт для мониторинга дискового пространства

**Ответ:**
```python
#!/usr/bin/env python3
import psutil
import smtplib
from email.mime.text import MIMEText
from datetime import datetime

# Конфигурация
THRESHOLD = 80  # Процент заполнения для алерта
EMAIL_FROM = "monitoring@example.com"
EMAIL_TO = "devops@example.com"
SMTP_SERVER = "smtp.example.com"

def check_disk_usage():
    """Проверяет использование дисков"""
    alerts = []
    
    # Получаем информацию о всех смонтированных дисках
    partitions = psutil.disk_partitions()
    
    for partition in partitions:
        try:
            usage = psutil.disk_usage(partition.mountpoint)
            percent_used = usage.percent
            
            print(f"Проверка {partition.mountpoint}")
            print(f"  Всего: {usage.total / (1024**3):.2f} GB")
            print(f"  Использовано: {usage.used / (1024**3):.2f} GB ({percent_used}%)")
            print(f"  Свободно: {usage.free / (1024**3):.2f} GB")
            
            # Проверка превышения порога
            if percent_used > THRESHOLD:
                alert_msg = (
                    f"⚠️ ALERT: Диск {partition.mountpoint} заполнен на {percent_used}%\n"
                    f"Использовано: {usage.used / (1024**3):.2f} GB из "
                    f"{usage.total / (1024**3):.2f} GB\n"
                    f"Свободно: {usage.free / (1024**3):.2f} GB"
                )
                alerts.append(alert_msg)
                print(f"  🚨 ВНИМАНИЕ: Превышен порог {THRESHOLD}%!")
            
            print()
        except PermissionError:
            # Пропускаем диски, к которым нет доступа
            continue
    
    return alerts

def send_email_alert(alerts):
    """Отправляет email уведомление"""
    if not alerts:
        return
    
    subject = f"⚠️ Disk Space Alert - {datetime.now().strftime('%Y-%m-%d %H:%M')}"
    body = "\n\n".join(alerts)
    
    msg = MIMEText(body)
    msg['Subject'] = subject
    msg['From'] = EMAIL_FROM
    msg['To'] = EMAIL_TO
    
    try:
        with smtplib.SMTP(SMTP_SERVER) as server:
            server.send_message(msg)
        print(f"✅ Email отправлен на {EMAIL_TO}")
    except Exception as e:
        print(f"❌ Ошибка отправки email: {e}")

def send_to_prometheus():
    """Экспортирует метрики для Prometheus"""
    from prometheus_client import Gauge, start_http_server
    import time
    
    # Создаем метрики
    disk_usage_gauge = Gauge('disk_usage_percent', 'Disk usage in percent', ['mountpoint'])
    disk_free_bytes = Gauge('disk_free_bytes', 'Free disk space in bytes', ['mountpoint'])
    
    # Запускаем HTTP сервер для метрик
    start_http_server(8000)
    print("Prometheus metrics server started on :8000")
    
    while True:
        partitions = psutil.disk_partitions()
        for partition in partitions:
            try:
                usage = psutil.disk_usage(partition.mountpoint)
                disk_usage_gauge.labels(mountpoint=partition.mountpoint).set(usage.percent)
                disk_free_bytes.labels(mountpoint=partition.mountpoint).set(usage.free)
            except PermissionError:
                continue
        time.sleep(60)  # Обновление каждую минуту

if __name__ == "__main__":
    import sys
    
    if len(sys.argv) > 1 and sys.argv[1] == "--prometheus":
        send_to_prometheus()
    else:
        alerts = check_disk_usage()
        if alerts:
            send_email_alert(alerts)
```

**Использование:**
```bash
# Простая проверка
python3 disk_monitor.py

# Экспорт метрик для Prometheus
python3 disk_monitor.py --prometheus

# Добавить в cron для регулярной проверки
*/30 * * * * /usr/local/bin/disk_monitor.py
```

### 30. Golang: простой HTTP health check сервис

**Ответ:**
```go
package main

import (
    "encoding/json"
    "fmt"
    "log"
    "net/http"
    "os"
    "os/exec"
    "time"
)

type HealthStatus struct {
    Status      string            `json:"status"`
    Timestamp   time.Time         `json:"timestamp"`
    Version     string            `json:"version"`
    Checks      map[string]Check  `json:"checks"`
}

type Check struct {
    Status  string `json:"status"`
    Message string `json:"message,omitempty"`
}

var version = "1.0.0"

func checkDatabase() Check {
    // Проверка подключения к БД
    // В реальности здесь был бы ping к PostgreSQL/MySQL
    cmd := exec.Command("pg_isready", "-h", "localhost", "-U", "postgres")
    err := cmd.Run()
    
    if err != nil {
        return Check{
            Status:  "unhealthy",
            Message: "Database connection failed",
        }
    }
    return Check{Status: "healthy"}
}

func checkRedis() Check {
    // Проверка Redis
    cmd := exec.Command("redis-cli", "ping")
    output, err := cmd.Output()
    
    if err != nil || string(output) != "PONG\n" {
        return Check{
            Status:  "unhealthy",
            Message: "Redis connection failed",
        }
    }
    return Check{Status: "healthy"}
}

func checkDiskSpace() Check {
    // Проверка дискового пространства
    var stat os.Stat_t
    os.Stat("/", &stat)
    
    // Упрощенная проверка
    // В реальности использовать syscall.Statfs
    return Check{Status: "healthy"}
}

func healthHandler(w http.ResponseWriter, r *http.Request) {
    status := HealthStatus{
        Status:    "healthy",
        Timestamp: time.Now(),
        Version:   version,
        Checks:    make(map[string]Check),
    }
    
    // Запускаем проверки параллельно
    checks := map[string]func() Check{
        "database":   checkDatabase,
        "redis":      checkRedis,
        "disk_space": checkDiskSpace,
    }
    
    resultChan := make(chan struct {
        name  string
        check Check
    })
    
    for name, checkFn := range checks {
        go func(n string, fn func() Check) {
            resultChan <- struct {
                name  string
                check Check
            }{n, fn()}
        }(name, checkFn)
    }
    
    // Собираем результаты
    for i := 0; i < len(checks); i++ {
        result := <-resultChan
        status.Checks[result.name] = result.check
        
        if result.check.Status != "healthy" {
            status.Status = "unhealthy"
        }
    }
    
    // Устанавливаем HTTP статус
    w.Header().Set("Content-Type", "application/json")
    if status.Status == "healthy" {
        w.WriteHeader(http.StatusOK)
    } else {
        w.WriteHeader(http.StatusServiceUnavailable)
    }
    
    json.NewEncoder(w).Encode(status)
}

func readinessHandler(w http.ResponseWriter, r *http.Request) {
    // Простая проверка готовности
    w.WriteHeader(http.StatusOK)
    fmt.Fprintf(w, "ready")
}

func livenessHandler(w http.ResponseWriter, r *http.Request) {
    // Простая проверка живости
    w.WriteHeader(http.StatusOK)
    fmt.Fprintf(w, "alive")
}

func metricsHandler(w http.ResponseWriter, r *http.Request) {
    // Простые метрики в формате Prometheus
    w.Header().Set("Content-Type", "text/plain")
    fmt.Fprintf(w, "# HELP app_info Application info\n")
    fmt.Fprintf(w, "# TYPE app_info gauge\n")
    fmt.Fprintf(w, "app_info{version=\"%s\"} 1\n", version)
    
    fmt.Fprintf(w, "# HELP app_uptime_seconds Application uptime\n")
    fmt.Fprintf(w, "# TYPE app_uptime_seconds counter\n")
    fmt.Fprintf(w, "app_uptime_seconds %d\n", int(time.Since(startTime).Seconds()))
}

var startTime time.Time

func loggingMiddleware(next http.HandlerFunc) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next(w, r)
        log.Printf("%s %s %s", r.Method, r.RequestURI, time.Since(start))
    }
}

func main() {
    startTime = time.Now()
    
    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }
    
    http.HandleFunc("/health", loggingMiddleware(healthHandler))
    http.HandleFunc("/ready", loggingMiddleware(readinessHandler))
    http.HandleFunc("/live", loggingMiddleware(livenessHandler))
    http.HandleFunc("/metrics", loggingMiddleware(metricsHandler))
    
    log.Printf("Starting server on port %s", port)
    log.Printf("Version: %s", version)
    log.Fatal(http.ListenAndServe(":"+port, nil))
}
```

**Использование в Kubernetes:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  containers:
  - name: app
    image: myapp:latest
    ports:
    - containerPort: 8080
    livenessProbe:
      httpGet:
        path: /live
        port: 8080
      initialDelaySeconds: 30
      periodSeconds: 10
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 5
```

---

## Раздел 9: Troubleshooting и Performance

### 31. Как диагностировать высокую нагрузку на сервер?

**Ответ:**
**Пошаговый подход:**

**1. Общий обзор:**
```bash
# Load average
uptime
# 18:45:23 up 45 days, load average: 2.5, 3.2, 2.8

# Топ процессов
top
htop  # более удобный

# Краткая статистика
vmstat 1
```

**2. CPU:**
```bash
# CPU usage по процессам
ps aux --sort=-%cpu | head

# Детальная информация
mpstat -P ALL 1

# Какие процессы используют CPU
pidstat -u 1
```

**3. Memory:**
```bash
# Использование памяти
free -h

# По процессам
ps aux --sort=-%mem | head

# Детальная информация
vmstat -s
cat /proc/meminfo
```

**4. Disk I/O:**
```bash
# I/O статистика
iostat -xz 1

# Кто пишет на диск
iotop

# По процессам
pidstat -d 1
```

**5. Network:**
```bash
# Сетевая активность
iftop
nethogs  # по процессам

# Статистика интерфейсов
netstat -i
ss -s

# Открытые соединения
ss -tulpn
netstat -tulpn
```

**6. Анализ логов:**
```bash
# Ошибки в syslog
journalctl -p err -since "1 hour ago"

# Дисковые ошибки
dmesg | grep -i error

# OOM killer
grep -i "out of memory" /var/log/syslog
```

**7. Strace для debug:**
```bash
# Трассировка системных вызовов
strace -p <PID>

# Только file operations
strace -e open,read,write -p <PID>
```

### 32. Pod в Kubernetes не запускается. Как диагностировать?

**Ответ:**
**Пошаговая диагностика:**

**1. Статус Pod:**
```bash
kubectl get pods
kubectl describe pod <pod-name>
```

**Типичные статусы:**
- **Pending:** Не может быть назначен на ноду
- **CrashLoopBackOff:** Постоянно падает
- **ImagePullBackOff:** Не может скачать образ
- **Error:** Ошибка при запуске

**2. Причины Pending:**
```bash
# Проверить Events
kubectl describe pod <pod-name> | grep Events -A 20

# Причины:
# - Insufficient resources (CPU/Memory)
# - Node selector не совпадает
# - Taints/Tolerations
# - PersistentVolume не доступен
```

**3. CrashLoopBackOff:**
```bash
# Логи текущего контейнера
kubectl logs <pod-name>

# Логи предыдущего контейнера
kubectl logs <pod-name> --previous

# В real-time
kubectl logs -f <pod-name>

# Проверить команду и args
kubectl get pod <pod-name> -o yaml | grep -A 5 command
```

**4. ImagePullBackOff:**
```bash
# Проверить имя образа
kubectl get pod <pod-name> -o yaml | grep image

# Проверить imagePullSecrets
kubectl get pod <pod-name> -o yaml | grep -A 3 imagePullSecrets

# Тестировать pull вручную на ноде
docker pull <image>
```

**5. Debugging внутри Pod:**
```bash
# Exec в контейнер (если запустился)
kubectl exec -it <pod-name> -- /bin/bash

# Ephemeral container для debug (K8s 1.23+)
kubectl debug <pod-name> -it --image=busybox

# Копировать файлы из pod
kubectl cp <pod-name>:/path/to/file ./local-file
```

**6. Проблемы с сетью:**
```bash
# Проверить Service
kubectl get svc
kubectl describe svc <service-name>

# Проверить Endpoints
kubectl get endpoints

# Проверить DNS
kubectl run -it --rm debug --image=busybox --restart=Never -- nslookup kubernetes.default
```

**7. Resource constraints:**
```bash
# Проверить requests/limits
kubectl get pod <pod-name> -o yaml | grep -A 5 resources

# Проверить доступные ресурсы на нодах
kubectl top nodes
kubectl describe nodes | grep -A 5 "Allocated resources"
```

### 33. Медленные SQL запросы. Как оптимизировать?

**Ответ:**
**1. Идентификация slow queries:**

**PostgreSQL:**
```sql
-- Включить логирование медленных запросов
ALTER SYSTEM SET log_min_duration_statement = 1000; -- 1 sec

-- Посмотреть статистику запросов
SELECT query, calls, total_time, mean_time
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 10;

-- Активные запросы
SELECT pid, query, state, query_start
FROM pg_stat_activity
WHERE state != 'idle'
ORDER BY query_start;
```

**2. EXPLAIN ANALYZE:**
```sql
EXPLAIN ANALYZE
SELECT * FROM users WHERE email = 'test@example.com';

-- Ищем:
-- - Seq Scan (плохо для больших таблиц)
-- - Index Scan (хорошо)
-- - High cost numbers
-- - Actual time vs Planned
```

**3. Индексы:**
```sql
-- Создать индекс
CREATE INDEX idx_users_email ON users(email);

-- Composite index
CREATE INDEX idx_orders_user_date ON orders(user_id, created_at);

-- Partial index
CREATE INDEX idx_active_users ON users(email) WHERE active = true;

-- Проверить использование индексов
SELECT schemaname, tablename, indexname, idx_scan
FROM pg_stat_user_indexes
ORDER BY idx_scan;

-- Неиспользуемые индексы
SELECT schemaname, tablename, indexname
FROM pg_stat_user_indexes
WHERE idx_scan = 0 AND indexrelname NOT LIKE 'pg_toast%';
```

**4. Оптимизация запросов:**
- Избегать SELECT *
- Использовать LIMIT для пагинации
- Избегать N+1 queries (использовать JOIN)
- Использовать EXISTS вместо COUNT для проверки существования

**5. Database tuning:**
```sql
-- PostgreSQL настройки
shared_buffers = 4GB
effective_cache_size = 12GB
maintenance_work_mem = 1GB
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 100
random_page_cost = 1.1  # для SSD
work_mem = 64MB
```

**6. Connection pooling:**
- PgBouncer для PostgreSQL
- Ограничение max_connections

**7. Мониторинг:**
```bash
# pg_stat_statements extension
CREATE EXTENSION pg_stat_statements;

# Prometheus postgres_exporter
# Grafana dashboards для PostgreSQL
```

---

## Раздел 10: Общие вопросы

### 34. Опишите процесс деплоя новой версии приложения в production

**Ответ:**
**Идеальный процесс:**

**1. Подготовка:**
- Code review и approval
- Все тесты прошли (unit, integration, e2e)
- Создан release tag в Git
- Change management ticket создан
- Rollback plan готов

**2. Build:**
```yaml
# GitLab CI
build:
  stage: build
  script:
    - docker build -t $IMAGE:$VERSION .
    - docker push $IMAGE:$VERSION
    - docker tag $IMAGE:$VERSION $IMAGE:latest
```

**3. Deploy to staging:**
```bash
# Обновление Helm chart
helm upgrade myapp ./charts/myapp \
  --namespace staging \
  --set image.tag=$VERSION \
  --wait

# Smoke tests
curl https://staging.example.com/health
```

**4. Deploy to production (Blue-Green / Canary):**

**Blue-Green:**
```bash
# Deploy новая версия (green)
kubectl apply -f deployment-green.yaml

# Проверить здоровье
kubectl rollout status deployment/myapp-green

# Переключить traffic
kubectl patch service myapp -p '{"spec":{"selector":{"version":"green"}}}'

# Удалить старую версию после проверки
kubectl delete deployment myapp-blue
```

**Canary:**
```yaml
# ArgoCD Rollouts
apiVersion: argoproj.io/v1alpha1
kind: Rollout
spec:
  strategy:
    canary:
      steps:
      - setWeight: 10   # 10% traffic
      - pause: {duration: 5m}
      - setWeight: 50
      - pause: {duration: 5m}
      - setWeight: 100
```

**5. Мониторинг:**
- Проверка метрик (error rate, latency, throughput)
- Проверка логов на ошибки
- Алерты не срабатывают
- User-facing тесты

**6. Rollback если проблемы:**
```bash
# Helm
helm rollback myapp

# Kubernetes
kubectl rollout undo deployment/myapp

# ArgoCD
argocd app rollback myapp
```

**7. Post-deployment:**
- Обновить документацию
- Закрыть change ticket
- Ретроспектива если были проблемы

### 35. Что такое DevOps культура и как вы ее продвигаете?

**Ответ:**
**Основные принципы DevOps:**

**1. Collaboration:**
- Разрушение силосов между Dev и Ops
- Общие цели и метрики
- Cross-functional команды
- Регулярные sync meetings

**2. Automation:**
- "Automate everything that can be automated"
- CI/CD pipelines
- Infrastructure as Code
- Automated testing
- Automated monitoring and alerting

**3. Continuous Improvement:**
- Измерение метрик (DORA metrics)
- Post-mortems без обвинений (blameless)
- Регулярные ретроспективы
- Эксперименты и learning culture

**4. Shared Responsibility:**
- "You build it, you run it"
- On-call rotation для разработчиков
- Ops участвует в дизайне
- Общая ownership продукта

**Как я продвигаю:**

**1. Образование:**
- Внутренние митапы и knowledge sharing
- Documentation и runbooks
- Онбординг новых сотрудников
- Обучение лучшим практикам

**2. Инструменты:**
- Внедрение современных инструментов
- Self-service платформы для разработчиков
- Observability (не только monitoring)
- ChatOps (Slack integrations)

**3. Метрики:**
- **Deployment Frequency** — как часто деплоим
- **Lead Time** — от commit до production
- **MTTR** — среднее время восстановления
- **Change Failure Rate** — процент неудачных деплоев

**4. Процессы:**
- GitOps для декларативности
- Feature flags для безопасных rollout
- Infrastructure as Code review
- Automated compliance checks

**5. Культура:**
- Поощрение экспериментов
- "Fail fast, learn faster"
- Sharing incidents and learnings
- Celebrating successes together

### 36. Как вы расставляете приоритеты задач?

**Ответ:**
**Фреймворк приоритизации:**

**1. Срочность и важность (Eisenhower Matrix):**
- **Urgent + Important:** Production incidents, security breaches
- **Important, Not Urgent:** Optimization, technical debt, automation
- **Urgent, Not Important:** Некоторые запросы, interruptions
- **Neither:** Откладываем или не делаем

**2. Impact vs Effort:**
- **High Impact, Low Effort:** Делаем первыми (quick wins)
- **High Impact, High Effort:** Планируем в roadmap
- **Low Impact, Low Effort:** Делаем когда есть время
- **Low Impact, High Effort:** Обычно не делаем

**3. Категории задач:**

**P0 - Critical (немедленно):**
- Production down
- Security incidents
- Data loss risk

**P1 - High (сегодня):**
- Production performance issues
- Blocked deployments
- Critical bugs affecting users

**P2 - Medium (эта неделя):**
- Feature deployments
- Non-critical bugs
- Improvements

**P3 - Low (когда получится):**
- Technical debt
- Documentation
- Nice-to-have features

**4. Мой подход:**
- Утро: проверка алертов, incidents, critical issues
- Планирование: 80% запланированных задач, 20% буфер для инцидентов
- Regular tasks: automation, monitoring improvements
- Long-term: architectural improvements, tech debt

**5. Коммуникация:**
- Прозрачность приоритетов для команды
- Push back на unrealistic deadlines
- Объяснение технического контекста stakeholders
- Regular updates по progress

### 37. Расскажите о сложном инциденте, который вы решили

**Ответ:**
**Пример ответа (адаптируйте под свой опыт):**

**Инцидент:** Production database перегрузка, API latency увеличилась с 50ms до 5000ms.

**Обнаружение:**
- Grafana алерт: High API latency
- PagerDuty эскалация
- Пользователи сообщают о медленной работе

**Диагностика (15 минут):**
1. Проверил Grafana dashboards:
   - API latency ↑↑↑
   - Database connections на максимуме (200/200)
   - Slow queries увеличились

2. Подключился к database:
```sql
SELECT * FROM pg_stat_activity WHERE state != 'idle';
-- Увидел 150+ long-running queries
```

3. Анализ slow queries:
```sql
SELECT query, calls, mean_time FROM pg_stat_statements ORDER BY mean_time DESC;
-- Нашел проблемный запрос без индекса
```

**Root cause:**
- Недавний деплой добавил новый endpoint
- Запрос делал full table scan на таблице 10M строк
- Нет индекса на поле фильтрации
- Connection pool исчерпан

**Immediate mitigation (5 минут):**
1. Создал индекс в БД:
```sql
CREATE INDEX CONCURRENTLY idx_events_user_date 
ON events(user_id, created_at);
```

2. Временно увеличил connection pool (50 → 100)

3. Перезапустил подвисшие connections

**Результат:**
- Latency вернулась к норме через 10 минут
- Total incident duration: 30 минут

**Post-mortem (через день):**
1. Timeline событий
2. Root cause analysis
3. Action items:
   - Добавить обязательную EXPLAIN ANALYZE review для новых queries
   - Настроить алерты на slow queries (>100ms)
   - Добавить pre-production load testing
   - Создать runbook для подобных инцидентов
   - Index creation checklist для миграций

**Lessons learned:**
- Всегда проверять query performance перед деплоем
- Monitoring спас ситуацию (быстрое обнаружение)
- Важность runbooks для быстрой диагностики
- CREATE INDEX CONCURRENTLY для production

---

## Раздел 11: Вопросы к работодателю

Не забудьте задать свои вопросы на собеседовании! Это показывает вашу заинтересованность и помогает понять, подходит ли вам компания.

### Вопросы о технологиях:
1. Какой стек технологий используется в продакшене?
2. Какая облачная платформа (AWS/GCP/on-premise)?
3. Какая степень автоматизации сейчас? Что планируется улучшить?
4. Используете ли вы GitOps подход?
5. Какие инструменты мониторинга и логирования?

### Вопросы о процессах:
6. Как устроен процесс деплоя? Как часто деплоите?
7. Есть ли практика code review для IaC?
8. Как организован on-call? Какая частота инцидентов?
9. Проводятся ли post-mortems после инцидентов?
10. Как команда справляется с технических долгом?

### Вопросы о команде:
11. Какой размер DevOps команды? Структура?
12. Как происходит взаимодействие с разработчиками?
13. Есть ли возможность обучения и профессионального роста?
14. Какие конференции/курсы компания поддерживает?
15. Как проходит онбординг новых сотрудников?

### Вопросы о культуре:
16. Как принимаются технические решения?
17. Есть ли возможность экспериментировать с новыми технологиями?
18. Как команда делится знаниями?
19. Баланс между поддержкой и развитием (support vs project work)?
20. Remote-first или офисная культура?

---

## Бонус: Полезные ресурсы для подготовки

### Книги:
- "The Phoenix Project" — про DevOps культуру
- "Site Reliability Engineering" (Google) — про SRE практики
- "Kubernetes in Action" — глубокое погружение в K8s
- "Database Reliability Engineering" — про работу с БД

### Онлайн ресурсы:
- Linux Academy / A Cloud Guru — курсы по DevOps
- Killer.sh — практика для CKA/CKAD сертификаций
- DigitalOcean Tutorials — отличные guides
- Dev.to / Medium — статьи от практиков

### Практика:
- Поднять собственный k8s кластер (kubeadm или managed)
- Создать pet project с полным CI/CD
- Участвовать в Open Source проектах
- Практиковать troubleshooting на тестовых системах

### Сертификации (опционально):
- CKA (Certified Kubernetes Administrator)
- AWS Solutions Architect / DevOps Engineer
- Terraform Associate
- Linux Foundation Certified Engineer

---

## Удачи на собеседовании! 🚀

Помните:
- Будьте честны — лучше сказать "не знаю, но могу изучить", чем выдумывать
- Рассказывайте про реальный опыт и примеры
- Задавайте встречные вопросы — это показывает ваш интерес
- Не бойтесь признавать ошибки из прошлого опыта — важно что вы из них извлекли

**Покажите не только технические знания, но и:**
- Способность к обучению
- Teamwork и коммуникацию
- Problem-solving подход
- Passion к DevOps культуре

**Slotegrator — это iGaming компания, так что могут быть дополнительные вопросы про:**
- Работу с высоконагруженными системами
- 24/7 availability
- Multi-region deployments
- Compliance и security в гемблинге
- DDoS protection (актуально для гемблинга)
