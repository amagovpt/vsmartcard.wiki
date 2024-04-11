# Projeto de Cartão de Cidadão Virtual
A implementação do cartão de cidadão virtual encontra-se no branch `cartao-cidadao`.

## Funcionalidades
Este projeto oferece as seguintes funcionalidades:
- **Leitura de Dados**: Possibilidade de ler dados de identidade, MRZ, foto e notas (CC1).
- **Verificação e mudança de PINs**: Simule operações de verificação e mudança de PIN de assinatura e autenticação.
- **Assinatura de Dados**: Capacidade de assinar dados usando chaves controladas pelo utilizador.

## Cartões
Todos os dados do cartão virtual (identidade, foto, certificados, etc) encontram-se num ficheiro json codificados em base64.

# Instalação
O projeto é baseado no projeto [umbrella vsmartcard](https://github.com/frankmorgner/vsmartcard). Para obter o projeto faça clone do mesmo:

    git clone https://github.com/amagovpt/vsmartcard
    cd vsmartcard
    git checkout cartao-cidadao
    git submodule update --init --recursive

## Windows
Para instalar o projeto em Windows poderá utilizar os binários disponibilizados na secção de releases. Depois de extrair os binários deverá instalar o driver vpcd, configurar o mesmo e correr o programa **vicc**.
Para instalar o driver vpcd deverá:
1. Instalar os certificados de teste. Poderá fazê-lo dando double-click em `BixVReader.cer` e adicionar o certificado para a `Trusted Root Certification Authority` e `Trusted Publishers` no computador local (não no *Utilizador Atual*)
2. Execute o instalador `BixVReaderInstaller.msi`

Após a instalação do driver, poderá configurar o virtual reader editando o ficheiro `C:\Windows\BixVReader.ini`.

Finalmente, poderá iniciar o vsmartcard utilizando o executável da seguinte forma:

    vicc.exe -t {PTEID1 | PTEID2} --pteid-data <card_file>.json

Caso decida fazer modificações às funcionalidades do projeto, poderá fazer build dos binários utilizando o serviço de deployment [appveyor](https://www.appveyor.com/).

## Linux
Na diretoria `virtualsmartcard` (`cd virtualsmartcard`) deverá correr os seguintes comandos para configuração, build e instalação do projeto:

    autoreconf --verbose --install
    ./configure --sysconfdir=/etc
    make
    make install

Poderá configurar o nome do _virtual reader_ editando o ficheiro de configuração em `/etc/reader.conf.d/`

### Dependências
Recomendamos utilizar [python virtual environments ](https://docs.python.org/3/library/venv.html) para executar o vsmartcard. Poderá fazê-lo da seguinte forma em qualquer diretoria:
    
    python3 -m venv venv/
    source venv/bin/activate
    pip install -r path/to/vsmartcard/requirements.txt

O script `vicc` poderá ser encontrado na diretoria `virtualsmartcard/src/vpicc/`. Execute o vicc da seguinte forma:

    ./vicc -t {PTEID1 | PTEID2} --pteid-data <card_file>.json

### Debug em Linux
Para o caso de necessidade de debug, poderá fazê-lo com [debugpy](https://github.com/microsoft/debugpy):

    python3 -m debugpy --listen 5678 --wait-for-client ./vicc -v -t PTEID --pteid-data <card_file>.json --pteid_version=2 -vvv

# Cartões de Cidadão
Na diretoria `vsmartcard/virtualsmartcard/src/vpicc/` irá encontrar 2 ficheiros json contendo dados necessários para emular um cartão de cidadão. Estes ficheiros json não contêm os certificados necessários para simular assinaturas ou autenticação. Poderá gerar os certificados usando as instruções da próxima secção.

| Cartão | PIN autenticação | PIN assinatura |
| ------ | ---------------- | ------------   |
|  cc1.json  |     1111     |     1234       |
|  cc2.json  |     1111     |     1234      |

**NOTA**: De momento, os PINs são redefinidos durante o arranque do virtual smartcard.

# Geração de ficheiros json do cartão de cidadão
Na diretoria `vsmartcard/virtualsmartcard/src/vpicc/` irá encontrar um python script [generate_cc.py](https://github.com/amagovpt/vsmartcard/blob/cartao-cidadao/virtualsmartcard/src/vpicc/generate_cc.py). Este script gera uma cadeia de certificados que simula a estrutura e características técnicas da PKI do Cartão de Cidadão português. 
De momento, apenas a geração de certificados é suportada; outros dados do cartão permanecem estáticos. Os cartões gerados destinam-se apenas para uso em testes.

## Utilização

### Dependências
<details><summary>Linux</summary>
Poderá encontrar o ficheiro `requirements.txt` na diretoria raiz do projeto.

    python3 -m venv venv/
    source venv/bin/activate
    pip install -r path/to/vsmartcard/requirements.txt

</details>
<details><summary>Windows</summary>
Poderá encontrar o ficheiro `requirements.txt` na diretoria raiz do projeto.

    python3 -m venv venv/
    .\venv\Scripts\activate
    pip install -r path/to/vsmartcard/requirements.txt
</details>

O script é simples de utilizar, requerendo apenas 3 parâmetros:

    --pteid_version {cc1, cc2} Especifica a versão do Cartão de Cidadão Português.
    -i: Especifica o caminho para o ficheiro json de input. Os certificados gerados serão anexados aos conteúdos json deste ficheiro, mas o mesmo não será modificado.
        (Opcional) Caso o parâmetro seja vazio, o ficheiro de input será escolhido entre o `cc1_base.json` e `cc2_base.json`.
    -o: Especifica o caminho para o ficheiro json output onde os dados os novos dados gerados serão escritos. Se não fornecido, a saída será para card.json.
    -r (Opcional): Especifica o caminho para o qual irá ser exportado o certificado raiz. 

Gerar certificados para a versão 1 do CC:

    python3 generate_cc.py -o cc1.json --pteid_version=cc1


Gerar certificados para a versão 2 do CC:

    python3 generate_cc.py -o cc2.json --pteid_version=cc2
