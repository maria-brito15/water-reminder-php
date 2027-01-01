# Water Reminder

**Português** · [English](README.en.md)

Aplicação web que ajuda a manter o hábito de beber água: registra cada gole, calcula o próximo lembrete e conta os dias seguidos com a meta cumprida. Foi criada para aprender back-end com PHP.

![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![Bootstrap 5.3](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)

> **Status:** projeto de estudo, não recomendado para produção. O login automático guarda um hash em cookie, o que não é seguro em aplicações reais.

## Funcionalidades

- Cadastro, login e perfil de usuário
- Registro do horário do último gole
- Cálculo do próximo lembrete pelo intervalo escolhido
- Contagem de dias seguidos com a meta cumprida
- Layout adaptado a celular e computador

## Tecnologias

| Camada | Escolha |
|---|---|
| Back-end | PHP, organizado em classes |
| Interface | HTML e Bootstrap |
| Dados | Arquivo `db/db.json` |

## Como executar

```bash
git clone https://github.com/maria-brito15/water-reminder-php.git
cd water-reminder-php
```

```bash
php -S localhost:8000
```

Abra `http://localhost:8000/pages/index.php`. O PHP precisa de permissão de escrita em `db/db.json`.

## Estrutura do projeto

```
pages/      # páginas: início, login, cadastro, painel, perfil e saída
php/        # classes de login, registro, usuário, sequência de dias e dados
includes/   # cabeçalho e rodapé
db/         # dados em JSON
prints/     # imagens das telas
```

## Telas

**Página inicial**

<p align="center">
  <img src="prints/inicio_desktop.png" alt="Página inicial (computador)" height="300" />
  <img src="prints/inicio_mobile.png" alt="Página inicial (celular)" height="300" />
</p>

**Painel**

<p align="center">
  <img src="prints/dashboard_desktop.png" alt="Painel (computador)" height="300" />
  <img src="prints/dashboard_mobile.png" alt="Painel (celular)" height="300" />
</p>

**Perfil**

<p align="center">
  <img src="prints/perfil_desktop.png" alt="Perfil (computador)" height="300" />
  <img src="prints/perfil_mobile.png" alt="Perfil (celular)" height="300" />
</p>

**Cadastro**

<p align="center">
  <img src="prints/registro_desktop.png" alt="Cadastro (computador)" height="300" />
  <img src="prints/registro_mobile.png" alt="Cadastro (celular)" height="300" />
</p>

**Login**

<p align="center">
  <img src="prints/login_desktop.png" alt="Login (computador)" height="300" />
  <img src="prints/login_mobile.png" alt="Login (celular)" height="300" />
</p>

---

Desenvolvido por [Duda P. Brito](https://dudabrito.netlify.app/)

Se este projeto te ajudou, [me paga um café no Ko-fi](https://ko-fi.com/dudapbrt) ☕
