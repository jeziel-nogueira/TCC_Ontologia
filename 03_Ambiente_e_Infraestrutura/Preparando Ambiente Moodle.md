# Guia Completo: Ambiente Moodle + iAssign (iTarefa) + iVProg no WSL 2 com Antigravity IDE

---

## 1. Instalação e Preparação do WSL 2 (Debian)

### 1.1. No Windows (PowerShell como Administrador)
Execute o comando para instalar a distribuição Debian:

```powershell
wsl --install -d Debian
```

> [!NOTE]
> Defina um usuário (ex.: `jeziel`) e uma senha quando solicitado durante a inicialização.

### 1.2. Habilitar o `systemd` no Debian
No terminal do Debian recém-aberto, edite o arquivo de inicialização do WSL:

```bash
sudo nano /etc/wsl.conf
```

Adicione o conteúdo:

```ini
[boot]
systemd=true
```

* Salve com `Ctrl + O`, `Enter`, e saia com `Ctrl + X`.

No **PowerShell do Windows**, reinicie o subsistema:

```powershell
wsl --shutdown
```

Reabra o Debian no terminal:

```powershell
wsl -d Debian
```

---

## 2. Instalação da Pilha LAMP (com PHP 8.2)

> [!WARNING]
> O Debian instala o PHP 8.4 por padrão, que gera conflitos com o Moodle 4 e os plugins legados do LInE. Por isso, utilizamos o repositório oficial do Sury para fixar na versão estável **PHP 8.2**.

### 2.1. Atualizar o sistema e instalar dependências essenciais

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y apache2 mariadb-server curl wget tar procps gnupg2 lsb-release ca-certificates apt-transport-https git unzip
```

### 2.2. Adicionar o repositório oficial do PHP (Sury)

```bash
sudo curl -sSLo /usr/share/keyrings/deb.sury.org-php.gpg https://packages.sury.org/php/apt.gpg
echo "deb [signed-by=/usr/share/keyrings/deb.sury.org-php.gpg] https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/sury-php.list
sudo apt update
```

### 2.3. Instalar o PHP 8.2 e as extensões exigidas pelo Moodle

```bash
sudo apt install -y php8.2 php8.2-cli libapache2-mod-php8.2 \
php8.2-mysql php8.2-xml php8.2-curl php8.2-zip php8.2-gd \
php8.2-intl php8.2-mbstring php8.2-soap php8.2-tokenizer
```

### 2.4. Ativar o PHP 8.2 e desativar versões conflitantes

```bash
sudo a2dismod php8.4 2>/dev/null || true
sudo a2enmod php8.2
sudo update-alternatives --set php /usr/bin/php8.2
```

### 2.5. Ajustar parâmetros no `php.ini`
Abra a configuração:

```bash
sudo nano /etc/php/8.2/apache2/php.ini
```

Localize com `Ctrl + W` e ajuste as seguintes diretivas:
* `max_input_vars = 5000` *(descomente removendo o `;` inicial se houver)*
* `memory_limit = 256M`
* `upload_max_filesize = 64M`
* `post_max_size = 64M`

Habilite e reinicie os serviços:

```bash
sudo systemctl enable --now apache2
sudo systemctl enable --now mariadb
sudo systemctl restart apache2
```

---

## 3. Configuração do Banco de Dados (MariaDB)

Execute o assistente inicial de segurança:

```bash
sudo mysql_secure_installation
```
*(Confirme com `Y` nas opções de segurança padrão).*

Acesse o console administrativo do banco de dados:

```bash
sudo mysql -u root -p
```

Crie o banco com codificação `utf8mb4` e o usuário dedicado:

```sql
CREATE DATABASE moodle DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'moodleuser'@'localhost' IDENTIFIED BY 'senha_moodle_aqui';
GRANT ALL PRIVILEGES ON moodle.* TO 'moodleuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## 4. Download e Instalação do Moodle

### 4.1. Configurar diretórios e permissões

```bash
# Criar o diretório de dados (moodledata) fora da raiz pública web
sudo mkdir -p /var/www/moodledata
sudo chown -R www-data:www-data /var/www/moodledata
sudo chmod -R 775 /var/www/moodledata

# Baixar o branch estável do Moodle 4.x
cd /var/www/html
sudo rm -rf index.html
sudo git clone -b MOODLE_403_STABLE git://git.moodle.org/moodle.git .

sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
```

### 4.2. Instalação Web Inicial
No Windows, abra o navegador e acesse: `http://localhost`.

Siga o assistente de instalação gráfica:
* **Diretório de dados:** `/var/www/moodledata`
* **Driver de banco:** MariaDB (nativo)
* **Usuário do banco:** `moodleuser`
* **Senha:** `senha_moodle_aqui`
* Conclua os passos na tela e crie o usuário Administrador.

---

## 5. Instalação do iAssign (iTarefa) e iVProg

### 5.1. Clonar os repositórios oficiais (LInE-IME-USP)

```bash
cd /tmp
# Repositório do módulo de atividades e plugins do Moodle
git clone https://github.com/LInE-USP/iAssign.git iassign_repo

# Repositório do iVProg HTML5/JS
git clone https://github.com/LInE-IME-USP/ivprog-html.git ivprog
```

### 5.2. Mover arquivos para a hierarquia correta do Moodle

```bash
# Mover o módulo principal para mod/iassign
sudo mv /tmp/iassign_repo/mod/iassign /var/www/html/mod/iassign

# Mover blocos e filtros auxiliares
if [ -d "/tmp/iassign_repo/blocks" ]; then sudo cp -r /tmp/iassign_repo/blocks/* /var/www/html/blocks/ 2>/dev/null || true; fi
if [ -d "/tmp/iassign_repo/filter" ]; then sudo cp -r /tmp/iassign_repo/filter/* /var/www/html/filter/ 2>/dev/null || true; fi

# Alocar o iVProg na pasta de módulos interativos do iAssign
sudo mkdir -p /var/www/html/mod/iassign/ilm
sudo mv /tmp/ivprog /var/www/html/mod/iassign/ilm/ivprog
```

### 5.3. Aplicar correções de sintaxe e versão (Compatibilidade Moodle 4 / PHP 8.2)

1. **Correção do erro de parêntese extra no `locallib.php`:**
   ```bash
   sudo sed -i 's/\$paramsStr\.= "&MA_POST_ArchiveTeacher=true");/\$paramsStr\.= "\&MA_POST_ArchiveTeacher=true";/g' /var/www/html/mod/iassign/locallib.php
   ```

2. **Atualização do `version.php` do módulo principal (`mod_iassign`):**
   ```bash
   sudo bash -c 'cat << "EOF" > /var/www/html/mod/iassign/version.php
   <?php
   defined("MOODLE_INTERNAL") || die();

   $plugin->version   = 2021020700;
   $plugin->requires  = 2020061500;
   $plugin->component = "mod_iassign";
   $plugin->maturity  = MATURITY_STABLE;
   $plugin->release   = "2.8.01";
   $plugin->cron      = 60;
   EOF'
   ```

3. **Sincronização dos arquivos `version.php` de Bloco e Filtro:**
   ```bash
   sudo bash -c 'cat << "EOF" > /var/www/html/blocks/iassign_block/version.php
   <?php
   defined("MOODLE_INTERNAL") || die();

   $plugin->version   = 2021020700;
   $plugin->requires  = 2020061500;
   $plugin->component = "block_iassign_block";
   $plugin->maturity  = MATURITY_STABLE;
   EOF'

   sudo bash -c 'cat << "EOF" > /var/www/html/filter/iassign_filter/version.php
   <?php
   defined("MOODLE_INTERNAL") || die();

   $plugin->version   = 2021020700;
   $plugin->requires  = 2020061500;
   $plugin->component = "filter_iassign_filter";
   $plugin->maturity  = MATURITY_STABLE;
   EOF'
   ```

### 5.4. Permissões e Limpeza de Cache

```bash
sudo chown -R www-data:www-data /var/www/html/mod/iassign /var/www/html/blocks /var/www/html/filter
sudo chmod -R 755 /var/www/html/mod/iassign
sudo php /var/www/html/admin/cli/purge_caches.php
```

### 5.5. Instalação das Tabelas no Moodle
1. Acesse no navegador: `http://localhost/admin/index.php`.
2. A tela exibirá os três plugins com status verde (**Para ser instalado**).
3. Clique em **Atualizar base de dados do Moodle agora**.
4. Ao finalizar, clique em **Continuar**.

---

## 6. Configuração de Permissões para Desenvolvimento

Para permitir editar o código do iVProg sem restrições de permissão com seu usuário normal do WSL:

```bash
sudo usermod -aG www-data $USER
sudo chown -R $USER:www-data /var/www/html/mod/iassign
sudo chmod -R 775 /var/www/html/mod/iassign
```

---

## 7. Integração e Abertura no Antigravity IDE

### 7.1. Garantir dependências de rede no Debian
O servidor remoto do Antigravity depende de ferramentas de download e extração no Linux:

```bash
sudo apt update && sudo apt install -y wget curl tar procps
```

### 7.2. Configurar o comando rápido `agy` no terminal
Edite o arquivo de variáveis de terminal:

```bash
nano ~/.bashrc
```

Adicione ao final do arquivo:

```bash
agy() {
  local TARGET=$(readlink -f "${1:-.}")
  local AG_EXE="/mnt/c/Users/$USER/AppData/Local/Programs/Antigravity IDE/bin/antigravity-ide"
  
  if [ ! -f "$AG_EXE" ]; then
    AG_EXE="/mnt/c/Users/$USER/AppData/Local/Programs/Antigravity/bin/antigravity"
  fi

  "$AG_EXE" --remote "wsl+$WSL_DISTRO_NAME" "$TARGET" > /dev/null 2>&1 &
}
```

Salve com `Ctrl + O`, `Enter`, e saia com `Ctrl + X`. Recarregue as configurações:

```bash
source ~/.bashrc
```

### 7.3. Abrir o código do iVProg
Navegue até a pasta do projeto e chame o comando:

```bash
cd /var/www/html/mod/iassign/ilm/ivprog
agy .
```

> [!TIP]
> Alternativamente, dentro da janela do Antigravity, use `Ctrl + Shift + P` $\rightarrow$ **WSL: Connect to WSL** e abra a pasta `/var/www/html/mod/iassign/ilm/ivprog`.