# My Own Collection

   Коллекция Ansible с кастомным модулем для создания файлов и ролью для его использования.

   ## Содержание

   - **Модули:**
     - `my_own_module` - создает текстовый файл с заданным содержимым
   
   - **Роли:**
     - `file_setup` - использует my_own_module для создания файла с дефолтными параметрами

   ## Требования

   Ansible 2.9+

   ## Использование

   ### Использование модуля напрямую:
```yaml
   - hosts: localhost
     tasks:
       - name: Create file
         my_own_namespace.yandex_cloud_elk.my_own_module:
           path: /tmp/test.txt
           content: "Hello World"
```

   ### Использование роли:
```yaml
   - hosts: localhost
     roles:
       - file_setup
```

   ## Установка

```bash
   ansible-galaxy collection install my_own_namespace-yandex_cloud_elk-1.0.0.tar.gz
```

   ## Автор

   Spetnitsky D.I. (@songspeta)
