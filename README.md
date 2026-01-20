# Editor de Notas

Um editor de texto simples desenvolvido em Python usando Tkinter. Permite criar, editar, abrir e salvar arquivos de texto de forma fácil e intuitiva.

## 📋 Características

- Interface gráfica simples e intuitiva
- Abrir arquivos de texto existentes
- Salvar arquivos de texto
- Suporte a arquivos `.txt` e outros formatos
- Tratamento de erros com mensagens informativas
- Codificação UTF-8 para suporte a caracteres especiais

## 🚀 Requisitos

- Python 3.x
- Tkinter (geralmente incluído com Python)

## 📦 Instalação

1. Clone ou baixe este repositório
2. Certifique-se de ter Python 3.x instalado
3. O Tkinter geralmente vem pré-instalado com Python. Se não estiver disponível, instale-o:

### Windows
```bash
# Tkinter geralmente já está incluído
```

### Linux (Ubuntu/Debian)
```bash
sudo apt-get install python3-tk
```

### macOS
```bash
# Tkinter geralmente já está incluído
# Se necessário, instale via Homebrew
brew install python-tk
```

## 💻 Como Usar

1. Execute o arquivo `notes.py`:

```bash
python notes.py
```

2. A interface do editor será aberta com uma janela de 600x400 pixels

3. Use o menu **Arquivo** para:
   - **Abrir**: Abrir um arquivo de texto existente
   - **Salvar**: Salvar o conteúdo atual em um arquivo
   - **Sair**: Fechar o editor

## 📝 Funcionalidades Detalhadas

### Abrir Arquivo
- Clique em **Arquivo > Abrir**
- Selecione um arquivo de texto (.txt) ou qualquer outro arquivo
- O conteúdo será carregado no editor

### Salvar Arquivo
- Clique em **Arquivo > Salvar**
- Escolha o local e nome do arquivo
- O conteúdo será salvo com codificação UTF-8

## 🛠️ Estrutura do Código

```
notes.py
├── EditorNotas (classe principal)
│   ├── __init__: Inicializa a janela e componentes
│   ├── criar_menu: Cria o menu de arquivo
│   ├── abrir_arquivo: Abre e carrega arquivos
│   └── salvar_arquivo: Salva o conteúdo em arquivo
```

## 📄 Licença

Este projeto é de código aberto e está disponível para uso livre.

## 🤝 Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues ou enviar pull requests.

## 📧 Contato

Para dúvidas ou sugestões, abra uma issue no repositório.
