Ransomware Simulado em Python
Vamos implementar um ransomware exclusivamente educacional, para demonstrar como funciona a criptografia de arquivos, a recuperação dos dados e a geração de uma mensagem fictícia de resgate.

O programa terá quatro funcionalidades:
1. Criar arquivos fictícios para teste.
2. Criptografar os arquivos de teste.
3. Descriptografar os arquivos utilizando uma chave.
4. Gerar uma mensagem fictícia de resgate.
Segurança: o script trabalhará somente em uma pasta chamada laboratorio, preservará os arquivos originais e não afetará documentos pessoais ou outras pastas do computador.
1. Instalar a biblioteca
No Windows, abra o PowerShell e execute:
py -m pip install cryptography
2. Código Python completo
Crie um arquivo chamado ransomware_simulado.py.
3. Executar o programa
No PowerShell, execute:
py ransomware_simulado.py
O menu será apresentado:
RANSOMWARE SIMULADO

Menu de execução
1 - Criar arquivos de teste
2 - Criptografar cópias dos arquivos
3 - Descriptografar arquivos
4 - Gerar mensagem fictícia de resgate
0 - Sair
4. Como ficará a pasta do laboratório
laboratorio/
│
├── chave.key
├── MENSAGEM_RESGATE_SIMULADA.txt
│
└── arquivos_teste/
    ├── documento_teste.txt
    ├── documento_teste.txt.enc
    ├── documento_teste.recuperado.txt
    ├── anotacoes_teste.txt
    └── relatorio_teste.txt
A criptografia utiliza a biblioteca Fernet, que oferece criptografia autenticada. A chave é gerada automaticamente e armazenada na pasta do laboratório.
código pronto:

from pathlib import Path
from cryptography.fernet import Fernet, InvalidToken

# Todas as operações ficam limitadas a esta pasta do projeto.
BASE_DIR = Path(__file__).resolve().parent
LAB_DIR = BASE_DIR / "laboratorio"
TEST_DIR = LAB_DIR / "arquivos_teste"
KEY_FILE = LAB_DIR / "chave.key"
NOTE_FILE = LAB_DIR / "MENSAGEM_RESGATE_SIMULADA.txt"


def preparar_pastas():
    TEST_DIR.mkdir(parents=True, exist_ok=True)


def criar_arquivos_teste():
    preparar_pastas()

    exemplos = {
        "documento_teste.txt": "Documento fictício para o laboratório.\n",
        "anotacoes_teste.txt": "Este arquivo não contém dados pessoais.\n",
        "relatorio_teste.txt": "Amostra usada para testar criptografia e recuperação.\n",
    }

    for nome, conteudo in exemplos.items():
        destino = TEST_DIR / nome
        if not destino.exists():
            destino.write_text(conteudo, encoding="utf-8")

    print(f"Arquivos de teste criados/verificados em: {TEST_DIR}")


def obter_chave():
    """Carrega a chave existente ou cria uma nova chave Fernet."""
    LAB_DIR.mkdir(parents=True, exist_ok=True)

    if KEY_FILE.exists():
        return KEY_FILE.read_bytes()

    chave = Fernet.generate_key()
    KEY_FILE.write_bytes(chave)
    print(f"Chave criada em: {KEY_FILE}")
    print("Guarde essa chave. Sem ela, não será possível recuperar os arquivos.")
    return chave


def criptografar_arquivos():
    criar_arquivos_teste()
    cifra = Fernet(obter_chave())
    total = 0

    # Examina somente os .txt diretamente dentro da pasta de testes.
    for arquivo in TEST_DIR.glob("*.txt"):
        if arquivo.name.endswith(".recuperado.txt"):
            continue

        destino = arquivo.with_name(arquivo.name + ".enc")
        if destino.exists():
            print(f"Já existe, ignorando: {destino.name}")
            continue

        conteudo = arquivo.read_bytes()
        destino.write_bytes(cifra.encrypt(conteudo))
        total += 1

    print(f"\nConcluído: {total} cópia(s) criptografada(s).")
    print("Os arquivos originais foram preservados.")


def descriptografar_arquivos():
    if not KEY_FILE.exists():
        print("Chave não encontrada. Execute primeiro a criptografia.")
        return

    try:
        cifra = Fernet(KEY_FILE.read_bytes())
    except (ValueError, TypeError):
        print("A chave está inválida ou danificada.")
        return

    total = 0
    for arquivo in TEST_DIR.glob("*.txt.enc"):
        nome_original = arquivo.name[:-4]  # remove apenas o sufixo ".enc"
        destino = TEST_DIR / nome_original.replace(
            ".txt", ".recuperado.txt"
        )

        if destino.exists():
            print(f"Já existe, não será sobrescrito: {destino.name}")
            continue

        try:
            conteudo = cifra.decrypt(arquivo.read_bytes())
            destino.write_bytes(conteudo)
            total += 1
            print(f"Recuperado: {destino.name}")
        except InvalidToken:
            print(f"Não foi possível descriptografar: {arquivo.name}")

    print(f"\nConcluído: {total} arquivo(s) recuperado(s).")
    print("A recuperação foi salva em arquivos separados; nada foi sobrescrito.")


def gerar_mensagem_resgate():
    LAB_DIR.mkdir(parents=True, exist_ok=True)

    mensagem = """========================================
      SIMULAÇÃO EDUCACIONAL DE RANSOMWARE
========================================

Seus arquivos de teste foram usados em uma
demonstração de criptografia.

ISTO É APENAS UMA SIMULAÇÃO:
- Nenhum arquivo pessoal foi alterado.
- Nenhum pagamento é solicitado.
- Os arquivos originais foram preservados.
- Use a opção de recuperação do laboratório.

Em um incidente real, não pague o resgate.
Isole o equipamento da rede, comunique a equipe
de segurança e recupere os dados de backups
confiáveis após verificar o ambiente.

========================================
"""

    NOTE_FILE.write_text(mensagem, encoding="utf-8")
    print(f"Mensagem fictícia criada em: {NOTE_FILE}")


def menu():
    preparar_pastas()

    while True:
        print("\n===== RANSOMWARE SIMULADO =====")
        print("1 - Criar arquivos de teste")
        print("2 - Criptografar cópias dos arquivos")
        print("3 - Descriptografar (recuperar) arquivos")
        print("4 - Gerar mensagem fictícia de resgate")
        print("0 - Sair")

        opcao = input("Escolha uma opção: ").strip()

        if opcao == "1":
            criar_arquivos_teste()
        elif opcao == "2":
            criptografar_arquivos()
        elif opcao == "3":
            descriptografar_arquivos()
        elif opcao == "4":
            gerar_mensagem_resgate()
        elif opcao == "0":
            print("Encerrando o laboratório.")
            break
        else:
            print("Opção inválida. Tente novamente.")


if __name__ == "__main__":
    menu()

ransomware_simulado.py
 Baixar script Python⁠
6. Resultado esperado para o trabalho
Ao executar o projeto, você conseguirá demonstrar:
- Criação de arquivos fictícios.
- Transformação de arquivos em conteúdo criptografado.
- Recuperação utilizando a chave correta.
- Geração de uma mensagem de resgate simulada.
Conclusão: o experimento demonstra como um ransomware pode tornar arquivos inacessíveis por criptografia e por que backups e gerenciamento seguro de chaves são fundamentais para a recuperação dos dados.


Keylogger Simulado em Python – Demonstração prática
Vamos criar um programa educacional que demonstra como um keylogger registra informações digitadas e como esses registros podem representar riscos à segurança.

from pathlib import Path
from datetime import datetime

PASTA = Path("laboratorio_keylogger")
ARQUIVO = PASTA / "captura_teclas.txt"
EMAIL = PASTA / "email_simulado.txt"


def preparar():
    PASTA.mkdir(exist_ok=True)


def iniciar_captura():
    preparar()

    print("\n=== KEYLOGGER EDUCACIONAL ===")
    print("Esta demonstração registra somente o texto")
    print("digitado voluntariamente neste programa.")
    print("Não digite senhas ou informações pessoais.")

    autorizacao = input("\nAutoriza a demonstração? (s/n): ")

    if autorizacao.lower() != "s":
        print("Operação cancelada.")
        return

    with open(ARQUIVO, "a", encoding="utf-8") as arquivo:
        arquivo.write(
            f"\nSessão iniciada: {datetime.now()}\n"
        )

        while True:
            texto = input("Digite um texto (/sair para terminar): ")

            if texto.lower() == "/sair":
                break

            arquivo.write(texto + "\n")
            arquivo.flush()

            print("[REGISTRADO]")

        arquivo.write("Sessão encerrada.\n")

    print("Captura finalizada.")


def visualizar_registros():
    preparar()

    if not ARQUIVO.exists():
        print("Nenhum registro encontrado.")
        return

    print("\n=== REGISTROS CAPTURADOS ===")
    print(ARQUIVO.read_text(encoding="utf-8"))


def simular_email():
    preparar()

    if not ARQUIVO.exists():
        print("Nenhum registro disponível.")
        return

    mensagem = f"""
ASSUNTO: Relatório de demonstração

Este é um e-mail fictício do laboratório.

Arquivo de registro: {ARQUIVO.name}

Nenhuma mensagem foi enviada.
Nenhuma conexão com a internet foi realizada.
"""

    EMAIL.write_text(mensagem, encoding="utf-8")

    print("E-mail simulado criado:", EMAIL)


def menu():
    while True:
        print("\n===== KEYLOGGER SIMULADO =====")
        print("1 - Iniciar captura")
        print("2 - Visualizar registros")
        print("3 - Simular envio de e-mail")
        print("0 - Sair")

        opcao = input("Escolha: ")

        if opcao == "1":
            iniciar_captura()

        elif opcao == "2":
            visualizar_registros()

        elif opcao == "3":
            simular_email()

        elif opcao == "0":
            print("Laboratório encerrado.")
            break

        else:
            print("Opção inválida.")


if __name__ == "__main__":
    menu()

2. Como executar
No Windows 10/11:
1. Instale o Python.
2. Salve o código como keylogger_simulado.py.
3. Abra o PowerShell na pasta do arquivo.
4. Execute:
py keylogger_simulado.py

3. Demonstração do funcionamento
===== KEYLOGGER SIMULADO =====

1 - Iniciar captura
2 - Visualizar registros
3 - Simular envio de e-mail
0 - Sair

Escolha: 1

Autoriza a demonstração? (s/n): s

Digite um texto: Olá mundo
[REGISTRADO]

Digite um texto: Teste de segurança
[REGISTRADO]

Digite um texto: /sair

Captura finalizada.

4. Arquivos gerados
laboratorio_keylogger/
│
├── captura_teclas.txt
└── email_simulado.txt
O arquivo captura_teclas.txt armazenará os textos digitados. O segundo arquivo demonstrará como seria preparada uma mensagem de e-mail, sem transmissão.

5. O que apresentar no trabalho
Recurso | O que demonstra
Captura de texto | Monitoramento de entradas
Arquivo TXT | Armazenamento dos registros
Histórico | Auditoria das atividades
E-mail simulado | Risco de vazamento de informações

Conclusão: o projeto demonstra o princípio de funcionamento de um keylogger e permite discutir privacidade, antivírus, firewall e monitoramento de atividades suspeitas.


Reflexão sobre Defesa: Keylogger e Ransomware
1. Introdução
Os malwares conhecidos como Keylogger e Ransomware representam ameaças importantes à segurança da informação.
- Keylogger: programa que registra teclas digitadas, podendo capturar informações confidenciais, como senhas e dados pessoais.
- Ransomware: malware que criptografa arquivos e impede o acesso às informações, geralmente exigindo pagamento para supostamente recuperá-las.
A prevenção contra essas ameaças exige medidas técnicas e conscientização dos usuários.

2. Medidas de prevenção e defesa
2.1. Antivírus
O antivírus identifica, bloqueia e remove programas maliciosos.
Medidas recomendadas:
- Manter o antivírus atualizado.
- Ativar proteção em tempo real.
- Realizar verificações periódicas.
- Investigar alertas de segurança.
2.2. Firewall
O firewall controla o tráfego de dados entre o computador e a rede.
Medidas recomendadas:
- Manter o firewall ativado.
- Bloquear conexões suspeitas.
- Controlar programas com acesso à internet.
- Monitorar comunicações desconhecidas.

2.3. Sandboxing
Sandbox é um ambiente isolado utilizado para executar e analisar programas sem expor diretamente o sistema principal.
Medidas recomendadas:
- Utilizar máquinas virtuais.
- Executar programas suspeitos em ambientes isolados.
- Evitar compartilhamento de pastas com o computador principal.
- Restaurar snapshots após os testes.

2.4. Conscientização do usuário
O comportamento do usuário é fundamental para evitar infecções.
Medidas recomendadas:
- Não abrir anexos desconhecidos.
- Evitar links suspeitos.
- Não instalar programas de origem duvidosa.
- Utilizar senhas fortes e autenticação em dois fatores.
- Manter o sistema operacional atualizado.

3. Medidas específicas contra cada ameaça
Ameaça | Medida de proteção
Keylogger | Antivírus e monitoramento de processos
Keylogger | Autenticação multifator
Keylogger | Proteção de senhas e credenciais
Ransomware | Backups frequentes e offline
Ransomware | Controle de permissões de arquivos
Ransomware | Atualizações de segurança
Ambos | Firewall e sandboxing

4. Plano de resposta a incidentes
Se houver suspeita de infecção:
1. Isolar o equipamento
      Desconectar o computador da internet e da rede local, quando houver suspeita de infecção ativa.
2. Identificar a ameaça
      Investigar processos, arquivos e alertas do antivírus.
3. Proteger as informações
      Preservar evidências e impedir novos acessos indevidos.
4. Remover a ameaça
      Utilizar ferramentas confiáveis de segurança ou suporte especializado.
5. Recuperar os arquivos
      Restaurar os dados utilizando backups confiáveis e verificados.
6. Trocar credenciais
      Alterar senhas potencialmente comprometidas usando um dispositivo confiável.

5. Comparação das ameaças

Característica | Keylogger | Ransomware
Objetivo | Capturar informações digitadas | Bloquear acesso aos arquivos
Principal risco | Roubo de informações | Perda de acesso aos dados
Impacto | Privacidade e credenciais | Disponibilidade dos dados
Defesa principal | Proteção de endpoints e credenciais | Backups e proteção de endpoints

6.Conclusão
   
A realização deste projeto permite compreender como Keyloggers e Ransomwares podem comprometer a segurança de computadores e informações pessoais.
O Keylogger demonstra os riscos relacionados à captura indevida de informações digitadas, enquanto o Ransomware demonstra como a criptografia maliciosa pode impedir o acesso aos arquivos.
Para evitar esses ataques, é fundamental utilizar antivírus atualizado, firewall, ambientes isolados para testes, backups seguros e boas práticas de navegação.
A segurança digital depende não apenas da tecnologia, mas também da responsabilidade e conscientização dos usuários.
