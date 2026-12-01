# ansible-frontend

## Ansible Static Web Scaffolder (CLI-like Generator)

### Installing Ansible

```
$ sudo apt update
$ sudo apt install software-properties-common
$ sudo add-apt-repository --yes --update ppa:ansible/ansible
$ sudo apt install ansible
```

### Structure

```
project/
├── playbook.yml
├── content/
│   ├── post-1/
│   │   ├── title.txt
│   │   ├── desc.txt
│   │   └── image.jpg
│   └── post-2/
│       ├── title.txt
│       ├── desc.txt
│       └── image.jpg
└── templates/
    ├── html.txt
    ├── css.txt
    └── js.txt
```

### Generate

ansible-playbook playbook.yml

### Run

python3 -m http.server 8080
