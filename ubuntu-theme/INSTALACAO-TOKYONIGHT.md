# Instalação do tema Tokyonight no Ubuntu (GNOME)

Guia para replicar o setup visual neste notebook em Ubuntu 26.04 LTS com GNOME Shell 50.

## Estado final

| Componente | Tema aplicado | Origem |
| --- | --- | --- |
| Shell (barra e overview) | `Tokyonight-BL-LB-Dark-Moon` | pasta `Tokyonight-BL-LB-dark-Moon/` |
| Janelas (mutter) | `Tokyonight-BL-LB-Dark-Moon` | pasta `Tokyonight-BL-LB-dark-Moon/` |
| GTK3 (apps antigos) | `Tokyonight-BL-LB-Dark-Moon` | pasta `Tokyonight-BL-LB-dark-Moon/` |
| GTK4 / libadwaita (Nautilus) | `Tokyonight-Dark-Moon` | repositório `Tokyonight-GTK-Theme` |
| Ícones | `Tela-circle-dark` (padrão) | Tela-circle |
| Ícones alternativos | `WhiteSur` (instalado, não aplicado) | pasta `01-WhiteSur/WhiteSur` |
| Cursor | `Yaru` (padrão) | não alterado |
| Botões da janela | `close,minimize,maximize:menu` | |

O Nautilus usa o GTK4 do repositório, e não o do `Tokyonight-BL-LB`. Isso foi escolhido de propósito, porque o repositório traz o GTK4 que funcionou no Nautilus.

## Referências

- Tema Tokyonight BL-LB (gnome-look): <https://www.gnome-look.org/p/1681315>
- Mesmo item no Pling, listado no README do repositório: <https://www.pling.com/p/1681315>
- Repositório GTK Tokyonight: <https://github.com/Fausto-Korpsvart/Tokyonight-GTK-Theme>
- Tela-circle (ícones): <https://github.com/vinceliuice/Tela-circle-icon-theme>
- WhiteSur (ícones, pasta local `01-WhiteSur/WhiteSur`): <https://github.com/vinceliuice/WhiteSur-icon-theme>
- Extensão User Themes (extensions.gnome.org): <https://extensions.gnome.org/extension/19/user-themes/>
- sassc (compila SCSS usado pelo instalador do repositório): <https://github.com/sass/sassc>

## Pré-requisitos

- Ubuntu 26.04 LTS com GNOME Shell 50. Confirme com `gnome-shell --version`. Se a versão for diferente, a extensão User Themes precisa ser da mesma série.
- Pacotes: `git`, `rsync`, `gnome-tweaks` (opcional, para a interface gráfica).
- `sassc`: necessário só para o passo 3. Com sudo: `sudo apt install sassc`.
- Os passos 1, 2 e 4 não precisam de root. O passo 4 usa `sudo apt` pelo caminho recomendado.

## Passo a passo

### 0. Backup do estado atual

```bash
B=~/.local/state/tokyonight-theme-backup
mkdir -p $B
gsettings list-recursively org.gnome.desktop.interface > $B/interface-before.txt
gsettings list-recursively org.gnome.desktop.wm.preferences > $B/wm-before.txt
gsettings get org.gnome.shell enabled-extensions > $B/extensions-before.txt
cp -a ~/.config/gtk-4.0 $B/gtk-4.0-before 2>/dev/null || true
```

### 1. Tema do shell, janelas e GTK3

Copie a pasta do tema para `~/.themes`:

```bash
cd ubuntu-theme
mkdir -p ~/.themes
cp -r Tokyonight-BL-LB-dark-Moon/Tokyonight-BL-LB-Dark-Moon ~/.themes/
```

Esse caminho contém `gnome-shell/`, `gtk-3.0/`, `gtk-2.0/`, `metacity-1/`, `plank/` e `index.theme`.

### 2. Ícones Tela-circle

O repositório do Tela-circle contém um instalador. Use `--help` para confirmar as opções antes de rodar:

```bash
git clone --depth 1 https://github.com/vinceliuice/Tela-circle-icon-theme.git
cd Tela-circle-icon-theme
./install.sh --help
./install.sh -c -d ~/.local/share/icons
cd ..
```

Resultado esperado: `~/.local/share/icons/Tela-circle-dark` (e `Tela-circle`, `Tela-circle-light`).

Atenção: o `index.theme` do tema BL-LB diz `IconTheme=Tela-circle-Dark` (com "D" maiúsculo), mas a pasta instalada é `Tela-circle-dark`. Use o nome da pasta na configuração.

### 2b. Ícones WhiteSur (alternativa ao Tela-circle)

A pasta `01-WhiteSur/WhiteSur` do projeto não traz `index.theme` nem o instalador do upstream. O `index.theme` foi adicionado nessa pasta, com os diretórios que existem. Os links `@2x` não são referenciados por ele e são excluídos da cópia.

A partir da pasta `ubuntu-theme`, copie para `~/.local/share/icons/WhiteSur` (não precisa de root):

```bash
mkdir -p ~/.local/share/icons/WhiteSur
rsync -a --exclude='*@2x' 01-WhiteSur/WhiteSur/ ~/.local/share/icons/WhiteSur/
gtk-update-icon-cache -f -t ~/.local/share/icons/WhiteSur
```

Resultado esperado: `~/.local/share/icons/WhiteSur/index.theme` e `icon-theme.cache`, sem erros do `gtk-update-icon-cache`.

Atenção: o pacote está incompleto. Não tem as pastas `devices`, `emblems` e `mimes`, e 347 links internos apontam para arquivos ausentes. Esses ícones caem no `Adwaita` pelo campo `Inherits=Adwaita,hicolor`.

Para usar WhiteSur no lugar do Tela-circle, veja o passo 5.

### 3. GTK4 para o Nautilus

Clone o repositório e instale só a variante escura com a paleta `moon`, linkando o GTK4 em `~/.config/gtk-4.0`:

```bash
git clone --depth 1 https://github.com/Fausto-Korpsvart/Tokyonight-GTK-Theme.git
cd Tokyonight-GTK-Theme/themes
./install.sh -c dark --tweaks moon -l -d ~/.themes
cd ../..
```

O `-l` apaga antes `~/.config/gtk-4.0/{assets, gtk.css, gtk-dark.css}` e cria links para `~/.themes/Tokyonight-Dark-Moon/gtk-4.0/`.

Se `sassc` não estiver instalado e não houver sudo, baixe os pacotes sem root e extraia localmente:

```bash
D=$(mktemp -d) && cd $D
apt-get download sassc libsass1
for f in *.deb; do dpkg-deb -x "$f" x; done
mkdir -p ~/.local/bin ~/.local/lib/tokyonight-sassc
cp -a x/usr/lib/x86_64-linux-gnu/libsass.so* ~/.local/lib/tokyonight-sassc/
cp x/usr/bin/sassc ~/.local/bin/sassc.real
printf '#!/bin/sh\nLD_LIBRARY_PATH=%s${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH} exec "%s/.local/bin/sassc.real" "$@"\n' "$HOME/.local/lib/tokyonight-sassc" "$HOME" > ~/.local/bin/sassc
chmod +x ~/.local/bin/sassc
cd / && rm -rf $D
export PATH=~/.local/bin:$PATH && sassc --version
```

Depois use `export PATH=~/.local/bin:$PATH` antes do `./install.sh`.

Após a instalação, confira:

```bash
ls -la ~/.config/gtk-4.0
```

Os três itens devem ser links para `~/.themes/Tokyonight-Dark-Moon/gtk-4.0/`.

### 4. Extensão User Themes

Esse é o passo necessário para o tema do shell aparecer no shell e no GNOME Tweaks.

**Caminho recomendado (com sudo):**

```bash
sudo apt install gnome-shell-extension-user-theme
```

O pacote instala a extensão no caminho do sistema, com o schema já incluído. Faça logout e login e habilite:

```bash
gnome-extensions enable user-theme@gnome-shell-extensions.gcampax.github.com
```

**Caminho sem root** (foi o que usamos aqui): baixe o `.deb` `gnome-shell-extension-user-theme` da mesma versão do GNOME Shell, extraia e copie para `~/.local/share/gnome-shell/extensions/user-theme@gnome-shell-extensions.gcampax.github.com/`.

Use `dpkg-deb -x` para extrair o pacote. Depois, o diretório `schemas/` precisa estar dentro da pasta da extensão, com o schema compilado. Sem ele, o `extension.js` falha ao chamar `this.getSettings()`:

```bash
E=~/.local/share/gnome-shell/extensions/user-theme@gnome-shell-extensions.gcampax.github.com
mkdir -p $E/schemas
cp <caminho-extraido>/usr/share/glib-2.0/schemas/org.gnome.shell.extensions.user-theme.gschema.xml $E/schemas/
glib-compile-schemas $E/schemas/
```

### 5. Aplicar as configurações

```bash
gsettings set org.gnome.desktop.interface gtk-theme 'Tokyonight-BL-LB-Dark-Moon'
gsettings set org.gnome.desktop.interface icon-theme 'Tela-circle-dark'
gsettings set org.gnome.desktop.wm.preferences theme 'Tokyonight-BL-LB-Dark-Moon'
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:menu'
gsettings set org.gnome.shell.extensions.user-theme name 'Tokyonight-BL-LB-Dark-Moon'
```

Se a extensão ainda não estiver na lista, adicione-a sem apagar as outras. Primeiro veja a lista atual com `gsettings get org.gnome.shell enabled-extensions` e depois use `gnome-extensions enable` (passo 4).

Tema escuro: confirme que `color-scheme` é `prefer-dark` (`gsettings get org.gnome.desktop.interface color-scheme`).

Para usar os ícones WhiteSur (passo 2b) no lugar do Tela-circle, troque só o ícone:

```bash
gsettings set org.gnome.desktop.interface icon-theme 'WhiteSur'
```

Para voltar ao Tela-circle, use `'Tela-circle-dark'`.

### 6. Logout e login

No Wayland, o GNOME Shell só recarrega extensões e temas no login. Faça logout e entre de novo.

### 7. Verificação

```bash
gnome-extensions info user-theme@gnome-shell-extensions.gcampax.github.com
gsettings get org.gnome.shell.extensions.user-theme name
gsettings get org.gnome.desktop.interface gtk-theme
journalctl --user -b -g 'user-theme|Theme parsing' --no-pager | tail -20
```

A extensão deve aparecer como ativa e o shell deve estar com o tema escuro. Abra o Nautilus (`nautilus`) e confira o GTK4.

Warning conhecido: `gtk-dark.css:...: 'border-spacing' is not a valid property name`. Vem do próprio tema e não impede o funcionamento.

### 8. Reverter

Restaure os valores anteriores (no backup do passo 0) e remova os arquivos instalados:

```bash
B=~/.local/state/tokyonight-theme-backup
gsettings set org.gnome.desktop.interface gtk-theme 'Yaru-dark'
gsettings set org.gnome.desktop.interface icon-theme 'Yaru-dark'
gsettings set org.gnome.desktop.wm.preferences theme 'Adwaita'
gsettings set org.gnome.desktop.wm.preferences button-layout ':minimize,maximize,close'
gsettings set org.gnome.shell.extensions.user-theme name ''
rm -rf ~/.themes/Tokyonight-BL-LB-Dark-Moon ~/.themes/Tokyonight-Dark-Moon*
rm -rf ~/.local/share/icons/WhiteSur
rm -rf ~/.config/gtk-4.0 && cp -a $B/gtk-4.0-before ~/.config/gtk-4.0 2>/dev/null || true
```

Depois faça logout e login.

## Troubleshooting

- **Extensão não aparece depois do login:** confira `gnome-extensions list` e o journal (`journalctl --user -b -g user-theme`). Se o diretório `schemas/` não existir dentro da pasta da extensão, o passo 4 caminho sem root não está completo.
- **Tema do shell não aparece no GNOME Tweaks:** o Tweaks procura o schema em `/usr/share/glib-2.0/schemas/`. Sem o pacote do apt, a opção pode não aparecer. Use o `gsettings set` do passo 5.
- **Nautilus com o tema antigo:** feche todas as janelas (`nautilus -q`) e abra de novo, porque o GTK4 é lido na inicialização.
- **Ícones WhiteSur sem alguns ícones:** esperado para `devices`, `emblems` e `mimes`, que não existem no pacote; o GTK usa o fallback `Adwaita`. Se nenhum ícone aparecer, rode `gtk-update-icon-cache -f -t ~/.local/share/icons/WhiteSur`.

## Prompt para aplicar em outra máquina

Copie o bloco abaixo e cole em um assistente de IA com acesso ao terminal no notebook:

```text
Instale o tema Tokyonight no Ubuntu 26.04 com GNOME Shell 50, seguindo o guia INSTALACAO-TOKYONIGHT.md deste projeto (pasta ubuntu-theme). Regras:

1. Antes de qualquer alteração, faça o backup descrito no passo 0 do guia.
2. Não use sudo, exceto no passo 4 (User Themes via apt), e só se houver sudo disponível sem senha; caso contrário use o caminho sem root do passo 4.
3. Instale os componentes nesta ordem: tema BL-LB em ~/.themes (passo 1), ícones Tela-circle (passo 2), ícones WhiteSur (passo 2b), GTK4 para o Nautilus via repositório Tokyonight-GTK-Theme com `-c dark --tweaks moon -l` (passo 3), extensão User Themes (passo 4), configurações gsettings (passo 5).
4. Nunca substitua configurações sem backup, e não apague arquivos fora dos caminhos listados no guia.
5. Ao final, informe que é preciso logout e login, e mostre a saída dos comandos de verificação do passo 7.
6. Se algo falhar, mostre o erro completo e pare antes de improvisar.

Referências: https://www.gnome-look.org/p/1681315, https://github.com/Fausto-Korpsvart/Tokyonight-GTK-Theme, https://github.com/vinceliuice/Tela-circle-icon-theme, https://extensions.gnome.org/extension/19/user-themes/
```
