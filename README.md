# Agenda-Contatos
# =========================
# AGENDA DE CONTATOS
# =========================

contatos = []


def exibir_contato(c, i=None):
    if i != None:
        print("\nindice:", i)

    print("nome:", c["nome"])
    print("telefone:", c["telefone"])
    print("email:", c["email"])
    print("aniversario:", str(c["dia"]).zfill(2) + "/" + str(c["mes"]).zfill(2))
    print("----------------------")


def validar_dia():
    while True:
        try:
            d = int(input("dia (1-31): "))
            if d >= 1 and d <= 31:
                return d
            print("dia invalido")
        except ValueError:
            print("digite numero")


def validar_mes():
    while True:
        try:
            m = int(input("mes (1-12): "))
            if m >= 1 and m <= 12:
                return m
            print("mes invalido")
        except ValueError:
            print("digite numero")


# =========================
# ORDENAÇÃO MANUAL
# =========================

def ordenar_nome(lista):
    n = len(lista)

    for i in range(n):
        for j in range(n - 1):
            if lista[j]["nome"].lower() > lista[j + 1]["nome"].lower():
                aux = lista[j]
                lista[j] = lista[j + 1]
                lista[j + 1] = aux


def ordenar_dia(lista):
    n = len(lista)

    for i in range(n):
        for j in range(n - 1):
            if lista[j]["dia"] > lista[j + 1]["dia"]:
                aux = lista[j]
                lista[j] = lista[j + 1]
                lista[j + 1] = aux


# =========================
# ADICIONAR
# =========================

def adicionar():
    print("\nADICIONAR")

    nome = input("nome: ")
    telefone = input("telefone: ")
    email = input("email: ")

    dia = validar_dia()
    mes = validar_mes()

    contato = {
        "nome": nome,
        "telefone": telefone,
        "email": email,
        "dia": dia,
        "mes": mes
    }

    contatos.append(contato)
    print("adicionado!")


# =========================
# LISTAR
# =========================

def listar():
    print("\nLISTA")

    if len(contatos) == 0:
        print("vazio")
        return

    copia = contatos.copy()
    ordenar_nome(copia)

    for c in copia:
        exibir_contato(c)


# =========================
# BUSCAR
# =========================

def buscar():
    print("\nBUSCAR")

    op = input("1-nome 2-telefone: ")

    encontrados = []

    if op == "1":
        txt = input("nome: ").lower()

        for c in contatos:
            if txt in c["nome"].lower():
                encontrados.append(c)

    elif op == "2":
        tel = input("telefone: ")

        for c in contatos:
            if c["telefone"] == tel:
                encontrados.append(c)

    else:
        print("op invalida")
        return

    if len(encontrados) == 0:
        print("n achou")
        return

    for c in encontrados:
        exibir_contato(c)


# =========================
# REMOVER
# =========================

def remover():
    print("\nREMOVER")

    if len(contatos) == 0:
        print("vazio")
        return

    nome = input("nome: ").lower()

    encontrados = []

    for i in range(len(contatos)):
        if nome in contatos[i]["nome"].lower():
            encontrados.append(i)

    if len(encontrados) == 0:
        print("n achou")
        return

    for i in encontrados:
        exibir_contato(contatos[i], i)

    try:
        idx = int(input("qual indice remove? "))

        if idx in encontrados:
            contatos.pop(idx)
            print("removido")
        else:
            print("indice invalido")

    except ValueError:
        print("erro")


# =========================
# ANIVERSARIANTES
# =========================

def aniversariantes_mes():
    print("\nANIVERSARIO MES")

    m = validar_mes()

    lista = []

    for c in contatos:
        if c["mes"] == m:
            lista.append(c)

    if len(lista) == 0:
        print("ninguem")
        return

    ordenar_dia(lista)

    for c in lista:
        exibir_contato(c)


# =========================
# ESTATISTICAS
# =========================

def estatisticas():
    print("\nESTATISTICAS")

    if len(contatos) == 0:
        print("vazio")
        return

    total = len(contatos)
    com_email = 0
    soma = 0

    for c in contatos:
        if c["email"] != "":
            com_email += 1
        soma += c["dia"]

    print("total:", total)
    print("com email:", com_email)
    print("sem email:", total - com_email)
    print("media dia:", soma / total)


# =========================
# ATUALIZAR
# =========================

def atualizar():
    print("\nATUALIZAR")

    if len(contatos) == 0:
        print("vazio")
        return

    busca = input("nome ou tel: ").lower()

    encontrados = []

    for i in range(len(contatos)):
        if busca in contatos[i]["nome"].lower() or busca == contatos[i]["telefone"]:
            encontrados.append(i)

    if len(encontrados) == 0:
        print("n achou")
        return

    for i in encontrados:
        exibir_contato(contatos[i], i)

    try:
        idx = int(input("qual indice? "))

        if idx not in encontrados:
            print("indice invalido")
            return

        c = contatos[idx]

        print("1 nome")
        print("2 telefone")
        print("3 email")
        print("4 dia")
        print("5 mes")

        op = input("campo: ")

        if op == "1":
            c["nome"] = input("novo nome: ")

        elif op == "2":
            c["telefone"] = input("novo tel: ")

        elif op == "3":
            c["email"] = input("novo email: ")

        elif op == "4":
            c["dia"] = validar_dia()

        elif op == "5":
            c["mes"] = validar_mes()

        else:
            print("op invalida")
            return

        print("atualizado")

    except ValueError:
        print("erro")


# =========================
# BÔNUS 1
# =========================

def proximos_aniversarios():
    print("\nPROXIMOS ANIVERSARIOS")

    m = validar_mes()

    lista = []

    for c in contatos:
        if c["mes"] == m or c["mes"] == m + 1:
            lista.append(c)

    if len(lista) == 0:
        print("ninguem")
        return

    ordenar_nome(lista)

    for c in lista:
        exibir_contato(c)


# =========================
# BÔNUS 2
# =========================

def cartao_contato():
    print("\nCARTAO DE VISITA")

    nome = input("nome: ").lower()

    encontrado = None

    for c in contatos:
        if nome in c["nome"].lower():
            encontrado = c
            break

    if encontrado == None:
        print("n achou")
        return

    c = encontrado

    print("+------------------------+")
    print("| NOME: " + c["nome"])
    print("| TEL : " + c["telefone"])
    print("| EMAIL: " + c["email"])
    print("| NASC : " + str(c["dia"]).zfill(2) + "/" + str(c["mes"]).zfill(2))
    print("+------------------------+")


# =========================
# MENU
# =========================

while True:

    print("\n===== AGENDA =====")
    print("1 adicionar")
    print("2 listar")
    print("3 buscar")
    print("4 remover")
    print("5 aniversariantes do mes")
    print("6 estatisticas")
    print("7 atualizar")
    print("8 proximos aniversarios")
    print("9 cartao de contato")
    print("0 sair")

    op = input("escolha: ")

    if op == "1":
        adicionar()

    elif op == "2":
        listar()

    elif op == "3":
        buscar()

    elif op == "4":
        remover()

    elif op == "5":
        aniversariantes_mes()

    elif op == "6":
        estatisticas()

    elif op == "7":
        atualizar()

    elif op == "8":
        proximos_aniversarios()

    elif op == "9":
        cartao_contato()

    elif op == "0":
        print("saindo...")
        break

    else:
        print("op invalida")
