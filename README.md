# Projeto de Automação de Planilhas




Este projeto Python automatiza a leitura e manipulação de dados de planilhas e arquivos de texto para gerar novas planilhas. Ele é projetado para simplificar tarefas de processamento de dados, como a organização de contas a pagar a partir de anotações em texto e a leitura de dados de vendas de lanches.




## Funcionalidades

- **Leitura de Dados de Vendas**: O script lê dados de uma planilha Excel (`vendas_de_lanches.xlsx`) para processamento.
- **Geração de Planilha de Contas a Pagar**: A partir de um arquivo de texto (`anotações.txt`), o script extrai informações de contas (Fornecedor, Descrição, Valor, Data de vencimento, Status) e as organiza em uma nova planilha Excel (`contas_a_pagar.xlsx`).




## Tecnologias Utilizadas

- **Python**: Linguagem de programação principal utilizada no desenvolvimento do script.
- **`openpyxl`**: Biblioteca Python para leitura e escrita de arquivos Excel (`.xlsx`).




## Como Usar

Para utilizar este projeto, siga os passos abaixo:

1.  **Clone o repositório** (se aplicável, caso esteja no GitHub):

    ```bash
    git clone <URL_DO_REPOSITORIO>
    cd <NOME_DO_REPOSITORIO>
    ```

2.  **Instale as dependências**:

    Certifique-se de ter o Python instalado. Em seguida, instale a biblioteca `openpyxl`:

    ```bash
    pip install openpyxl
    ```

3.  **Prepare os arquivos de entrada**:

    -   Certifique-se de que o arquivo `vendas_de_lanches.xlsx` esteja no mesmo diretório do script `app.py`.
    -   Crie ou atualize o arquivo `anotações.txt` no mesmo diretório, seguindo o formato:

        ```
        Fornecedor,Descrição,Valor,Data de vencimento,Status
        loja X,Compra de papel A4, 20.0,2025-04-10,Pendente
        Provedor Y, Serviço de internet,100.0,2025-04-15,Pago
        ...
        ```

4.  **Execute o script**:

    ```bash
    python app.py
    ```

    Após a execução, um novo arquivo `contas_a_pagar.xlsx` será gerado no mesmo diretório, contendo os dados formatados do `anotações.txt`.




## Estrutura de Arquivos

```
. \
├── app.py
├── anotações.txt
├── vendas_de_lanches.xlsx
└── contas_a_pagar.xlsx (gerado após a execução)
```




## Contribuição

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues ou pull requests para melhorias, correção de bugs ou novas funcionalidades.
