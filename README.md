# LAB 1 - Django Backend: Gerenciador de Tarefas

## Como usar no Replit

### 1. Instalar o Django
```
pip install django
```

### 2. Aplicar as migrações
```
python manage.py makemigrations
python manage.py migrate
```

### 3. Criar superusuário (admin)
```
python manage.py createsuperuser
```
> Sugestão de senha: `unama123456`

### 4. Rodar o servidor
```
python manage.py runserver 0.0.0.0:3000
```

---

## Estrutura do Projeto

```
django_lab/
├── manage.py
├── django_project/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
└── tasks/
    ├── models.py         ← Modelo Task
    ├── forms.py          ← Formulário TaskForm
    ├── views.py          ← CRUD (list, create, update, delete)
    ├── urls.py           ← Rotas do app
    ├── admin.py          ← Registro no painel admin
    └── templates/tasks/
        ├── task_list.html
        ├── task_form.html
        └── task_confirm_delete.html
```

## URLs disponíveis

| URL | Função |
|-----|--------|
| `/` | Lista de tarefas |
| `/create/` | Nova tarefa |
| `/update/<id>/` | Editar tarefa |
| `/delete/<id>/` | Excluir tarefa |
| `/admin/` | Painel administrador |
