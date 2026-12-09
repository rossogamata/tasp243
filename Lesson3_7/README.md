# Заняття 3.7. Робота з мережевими модулями Ansible
### Змістовний модуль 3 · Інфраструктура як код

> **Тип заняття:** групове заняття та самостійна робота.
>
> **Тривалість:** 120 хвилин.
>
> **Формат:** викладач пояснює особливості підключення до мережевого обладнання й демонструє модулі для читання та перевірки стану. Курсанти виконують вправу на лабораторному пристрої Cisco або перевіряють структуру inventory і playbook у режимі синтаксичної перевірки.

## Навчальні питання

1. Особливості підключення Ansible до мережевого обладнання.
2. Мережеві модулі Ansible та їхні збірки.
3. Початкові вимоги для підключення Ansible до мережевого пристрою.

## Мета заняття

Після заняття курсант може:

- пояснити відмінності підключення до мережевого пристрою від підключення до Linux-вузла;
- налаштувати inventory для `network_cli`;
- встановити й підключити platform-збірку для мережевого ОС;
- використати модулі читання стану, наприклад `ios_command` або `ios_facts`;
- застосувати `ios_config` для контрольованої змінної конфігурації;
- перевірити підключення й виконати playbook у check mode;
- обмежити зміни однією тестовою групою пристроїв;
- описати ризики автентифікації, привілеїв і необмеженого застосування.

## План заняття

| Час | Етап |
|---:|---|
| 10 хв | Повторення inventory, play і tasks |
| 20 хв | Відмінність мережевого вузла від Linux-вузла |
| 25 хв | Параметри підключення `network_cli` |
| 20 хв | Збірки й мережеві модулі |
| 20 хв | Демонстрація читання стану й перевірки конфігурації |
| 20 хв | Самостійна робота з inventory і playbook |
| 5 хв | Підсумок і контрольні питання |

## 1. Особливості підключення до мережевого обладнання

Ansible зазвичай запускається на control node і відкриває підключення до target node. Для мережевого пристрою немає стандартного агента Ansible і, як правило, немає Python-середовища для виконання модулів у системі пристрою. Підключення та трансляція команд виконуються через мережевий плагін підключення на control node.

```text
Control node
  ├─ inventory ── група мережевих пристроїв
  ├─ playbook ──── tasks із platform-модулями
  ├─ collection ─ Cisco/Juniper/Arista тощо
  └─ SSH/API ───────────► мережевий пристрій
```

### 1.1. Схема підключення до Linux і мережі

| Ознака | Linux/Unix managed node | Мережевий пристрій |
|---|---|---|
| Зв'язок | Найчастіше SSH або WinRM | Найчастіше SSH, рідше HTTP/HTTPS API |
| Модулі | Переміщуються та виконуються через Python на вузлі | Виконання та перетворення результатів відбуваються на control node |
| Inventory | `ansible_user`, `ansible_host`, Python interpreter | `ansible_connection`, `ansible_network_os` та параметри платформи |
| Підтвердження стану | Модулі файлової системи, пакетів, служб | Модулі фактів, команд або platform resource |
| Привілеї | Зазвичай `become`, sudo або відповідний механізм ОС | Зазвичай команда enable або власна роль адміністратора |

### 1.2. Способи підключення

**`network_cli`** відкриває SSH-сеанс і взаємодіє з CLI пристрою. Це поширений варіант для Cisco IOS/IOS XE, Arista EOS, Juniper Junos та інших платформ із відповідними collection-модулями.

**`httpapi`** використовує HTTP/HTTPS API пристрою. Параметри, схеми автентифікації й модулі залежать від vendor і використовуваної версії collection.

**`local`** у старих playbook означав запуск модуля на control node. Для сучасних мережевих platform-модулів його замінюють явним `network_cli`, `httpapi` або відповідним плагіном.

Не перемикайтеся на довільний плагін або transport без перевірки документації конкретної collection і версії пристрою.

### 1.3. Підвищення привілеїв

Доступ до виконання read-only команд і доступ до конфігураційного режиму можуть відрізнятися. Для Cisco IOS прикладом є:

```yaml
ansible_user: lab
ansible_password: "{{ vault_lab_password }}"
ansible_become: true
ansible_become_method: enable
ansible_become_password: "{{ vault_enable_password }}"
```

Не додавайте секрети в inventory або playbook і не виводьте повний inventory у журнал. Використовуйте Ansible Vault або зовнішнє сховище секретів.

## 2. Мережеві модулі Ansible

Модулі Ansible організовані в collections. Назва модуля має відповідати операційній системі пристрою.

| Завдання | Приклад для Cisco IOS |
|---|---|
| Зібрати факти | `cisco.ios.ios_facts` |
| Виконати read-only або show-команду | `cisco.ios.ios_command` |
| Застосувати рядок конфігурації | `cisco.ios.ios_config` |
| Керувати інтерфейсом як ресурсом | `cisco.ios.ios_interfaces` |
| Керувати VLAN | `cisco.ios.ios_vlans` |
| Керувати ACL | `cisco.ios.ios_acls` |

Приклад inventory:

```yaml
all:
  children:
    routers:
      hosts:
        lab-router-1:
          ansible_host: 192.0.2.10
          ansible_network_os: cisco.ios.ios
          ansible_connection: network_cli
          ansible_user: lab
```

Приклад читання стану:

```yaml
- name: Inspect Cisco IOS router
  hosts: routers
  gather_facts: false

  tasks:
    - name: Read selected facts
      cisco.ios.ios_facts:
        gather_subset:
          - min

    - name: Run show commands
      cisco.ios.ios_command:
        commands:
          - show version
          - show ip interface brief
      register: show_output

    - name: Display interface summary
      ansible.builtin.debug:
        var: show_output.stdout_lines
```

`ios_facts` повертає інформацію у структурованому вигляді для модулів і змінних. `ios_command` виконує клієнтські команди CLI; за замовчуванням Ansible не гарантує, що довільна команда є ідемпотентною. Для конфігурації віддавайте перевагу відповідним resource-модулям або `ios_config`.

Приклад контрольованої конфігурації:

```yaml
- name: Configure the loopback in a lab
  hosts: lab_router
  gather_facts: false

  tasks:
    - name: Set loopback description
      cisco.ios.ios_config:
        lines:
          - description ANSIBLE-LAB
        parents: interface Loopback100
        save_when: modified
```

Перед конфігураційним playbook:

1. перевірте відповідність імені пристрою й FQCN collection;
2. установіть граничний scope у inventory;
3. виконайте `check --diff`, якщо модуль підтримує check mode;
4. перегляньте відмінності та резервну копію;
5. застосуйте зміни вручну контрольованим запуском;
6. повторно перевірте стан і rollback-план.

Різні collection-модулі мають відмінну підтримку check mode. Не робіть висновок про режим перевірки лише за наявністю прапорця `--check`.

## 3. Початкові вимоги для підключення

### 3.1. На control node

- Встановлені `ansible-core` і сумісна версія Python.
- Встановлено platform-збірку, наприклад `cisco.ios`, та її залежності.
- Доступ до пристрою через мережу та SSH або API.
- SSH-клієнт або HTTP-клієнт із перевіреними параметрами.
- Ключі/сертифікати або облікові дані належної ролі.
- Узгоджені версії Ansible і collection з тестовим оточенням.

Встановлення collection:

```bash
ansible-galaxy collection install cisco.ios
ansible-galaxy collection list cisco.ios
```

Встановлення офіційної collection не встановлює обліковий запис або дозвіл на мережевому пристрої.

### 3.2. На мережевому пристрої

- Активний SSH-сервер або HTTP/HTTPS API;
- мережевий доступ із control node до призначеного порта;
- користувач із потрібною роллю або privilege level;
- для `network_cli` — сумісність алгоритмів SSH і термінальної взаємодії;
- увімкнений режим enable або еквівалентна привілейована роль, якщо це потрібно;
- тестовий VLAN або management-интерфейс для лабораторії;
- резервна копія конфігурації і визначений rollback.

Перевірка базової доступності на control node:

```bash
ping <device-ip>
ssh -l <username> <device-ip>
```

Не використовуйте значення адміністратора всередині прикладу для реального виробничого середовища.

### 3.3. Параметри inventory

| Параметр | Значення |
|---|---|
| `ansible_host` | Management IP або hostname пристрою |
| `ansible_connection` | Зазвичай `network_cli` або `httpapi` |
| `ansible_network_os` | Повне ім'я platform collection, наприклад `cisco.ios.ios` |
| `ansible_user` | Користувач з мінімальною потрібною роллю |
| `ansible_password` | Краще секрет із Vault або зовнішнього сховища |
| `ansible_become` | Чи потрібно підвищення привілеїв |
| `ansible_become_method` | Зазвичай `enable` для Cisco IOS |

Приклад лабораторного inventory із секретом у Vault:

```yaml
all:
  children:
    lab_router:
      hosts:
        lab-router-1:
          ansible_host: 192.0.2.10
          ansible_connection: network_cli
          ansible_network_os: cisco.ios.ios
          ansible_user: lab
          ansible_become: true
          ansible_become_method: enable
```

Секрети для пароля та enable-password покладіть в окремий Vault-файл і не відображайте їх у README.

## 4. Демонстраційний проєкт

Приклад у [`examples`](./examples) містить inventory і playbook для лабораторного Cisco IOS пристрою.

До демонстрації викладач встановлює на control node collection `cisco.ios`, замінює placeholder IP і додає Vault-секрети поза репозиторієм.

Команди демонстрації:

```bash
cd Lesson3_7/examples

ansible-galaxy collection list cisco.ios
ansible-inventory -i inventory.yaml --graph
ansible-inventory -i inventory.yaml --host lab-router-1

ansible lab_router -i inventory.yaml -m cisco.ios.ios_facts \
  -e '{"ansible_become_password":"..."}'

ansible-playbook -i inventory.yaml show.yaml --syntax-check
ansible-playbook -i inventory.yaml show.yaml
```

Не передавайте пароль відкритим фрагментом у shell history. Для лабораторії краще використовувати SSH-агент або Vault.

Приклад демонстрації виводить назву пристрою, версію ОС і вихід двох show-команд. Зміни конфігурації не виконуються.

## 5. Самостійна робота

### Завдання

Створіть або доповніть inventory і playbook у каталозі своєї робочої копії:

1. Створіть inventory-групу `lab_router`.
2. Задайте `ansible_host`, `ansible_connection: network_cli`, `ansible_network_os: cisco.ios.ios` та `ansible_user`.
3. Підключіть platform-збірку `cisco.ios`.
4. Створіть playbook із `gather_facts: false`.
5. Виконайте `ios_facts` і відобразіть hostname і версію пристрою.
6. Виконайте `ios_command` із двома read-only командами.
7. Виконайте playbook із групи лише одного лабораторного пристрою.
8. Перевірте текст помилки або успішний вивід і поясніть кожну змінну inventory.

Додаткове завдання: запустіть read-only playbook у check mode і поясніть, чи модуль підтримав check mode.

### Вимоги до звіту

У репозиторії залиште:

- inventory або посилання на inventory без секретів;
- playbook;
- текст команди перевірки;
- текст або скриншот успішного підключення;
- текст і пояснення фактичного виходу `ios_facts`;
- короткі висновки за кожним типом мережевого модуля;
- опис застосованого способу зберігання секретів.

Не публікуйте паролі, enable-паролі, приватні ключі, токени або повний running-config із чутливими даними.

## Типові помилки

- **Використовують `ansible.builtin.ping` для мережевого пристрою.** Для network_cli потрібен platform-модуль або модуль collection.
- **Не задають `ansible_network_os`.** Collection не може автоматично обрати правильну platform-реалізацію.
- **Надають Linux-параметри мережевому пристрою.** Не встановлюйте `ansible_python_interpreter` там, де він не потрібен модулем.
- **Запускають tasks на групі `all`.** Перше автоматизоване керування звужують до окремого лабораторного пристрою.
- **Зберігають пароль у inventory.** Секрети передаються через Vault або зовнішній менеджер секретів.
- **Вважають `ios_command` ідемпотентним конфігураційним модулем.** Команда не завжди перевіряє поточний стан; для узгодження стану вибирають відповідний resource-модуль чи `ios_config`.
- **Не перевіряють сумісність SSH і collection.** Поломка алгоритму або неправильна версія collection має бути діагностована до змін конфігурації.
- **Застосовують конфігурацію на production без backup і rollback.** Кожна зміна мережі потребує перевірки впливу й плану відновлення.

## Контрольні питання

1. Чому мережевий пристрій не потребує агента і зазвичай не має модулів Ansible у локальному Python?
2. У чому різниця між `network_cli` та `httpapi`?
3. Для чого потрібні `ansible_network_os` і `ansible_connection`?
4. Яку роль у Cisco-підключенні виконують `ansible_become` і `ansible_become_method`?
5. Чим `ios_facts` відрізняється від `ios_command`?
6. Коли для змінного стану краще використати resource-модуль або `ios_config`, а не довільну show/config command?
7. Які початкові вимоги мають бути виконані на control node і мережевому пристрої?
8. Як перевірити підключення до пристрою без порушення його конфігурації?
9. Як Ansible та колекція платформи узгоджують конфігурацію пристрою?

## Критерії оцінювання

| Критерій | Частка |
|---|---:|
| Коректний inventory і параметри підключення | 20% |
| Встановлена й узгоджена platform collection | 15% |
| Успішне читання facts або show-команд | 25% |
| Безпечне зберігання й передача секретів | 15% |
| Пояснення модулів і особливостей network_cli | 15% |
| Перевірка синтаксису або підключення й звіт | 10% |

## Офіційна документація

- [Ansible network best practices](https://docs.ansible.com/ansible/latest/network/getting_started/network_best_practices.html)
- [Working with network connection options](https://docs.ansible.com/ansible/latest/network/getting_started/network_connection_options.html)
- [Cisco IOS collection](https://docs.ansible.com/ansible/latest/collections/cisco/ios/)
- [Ansible Vault](https://docs.ansible.com/ansible/latest/vault_guide/index.html)
- [Network resource modules](https://docs.ansible.com/ansible/latest/network/user_guide/network_resource_modules.html)
