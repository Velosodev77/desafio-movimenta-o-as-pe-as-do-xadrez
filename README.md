# desafio-movimenta-o-as-pe-as-do-xadrez
# Desafio: Movimentando as Peças do Xadrez
# Trabalho de Ciência da Computação
# Autor: (coloque seu nome aqui)

# Representação do tabuleiro e das peças

class Tabuleiro:
    def __init__(self):
        self.tamanho = 8
        self.tabuleiro = [["." for _ in range(8)] for _ in range(8)]

    def exibir(self):
        print("\n   A B C D E F G H")
        for i in range(self.tamanho):
            print(f"{8 - i}  " + " ".join(self.tabuleiro[i]) + f"  {8 - i}")
        print("   A B C D E F G H\n")

    def atualizar_posicao(self, peca, destino):
        x, y = peca.posicao
        nx, ny = destino
        self.tabuleiro[x][y] = "."
        self.tabuleiro[nx][ny] = peca.simbolo
        peca.posicao = (nx, ny)


# Classe base para as peças
class Peca:
    def __init__(self, nome, simbolo, posicao):
        self.nome = nome
        self.simbolo = simbolo
        self.posicao = posicao  # (linha, coluna)

    def mover(self, destino, tabuleiro):
        if self.pode_mover(destino):
            tabuleiro.atualizar_posicao(self, destino)
            print(f"{self.nome} movido para {chr(destino[1]+65)}{8 - destino[0]}")
        else:
            print(f"Movimento inválido para {self.nome}!")


# Peças específicas com suas regras de movimento
class Rei(Peca):
    def pode_mover(self, destino):
        dx = abs(destino[0] - self.posicao[0])
        dy = abs(destino[1] - self.posicao[1])
        return dx <= 1 and dy <= 1


class Rainha(Peca):
    def pode_mover(self, destino):
        dx = abs(destino[0] - self.posicao[0])
        dy = abs(destino[1] - self.posicao[1])
        return dx == dy or dx == 0 or dy == 0


class Torre(Peca):
    def pode_mover(self, destino):
        return destino[0] == self.posicao[0] or destino[1] == self.posicao[1]


class Bispo(Peca):
    def pode_mover(self, destino):
        dx = abs(destino[0] - self.posicao[0])
        dy = abs(destino[1] - self.posicao[1])
        return dx == dy


class Cavalo(Peca):
    def pode_mover(self, destino):
        dx = abs(destino[0] - self.posicao[0])
        dy = abs(destino[1] - self.posicao[1])
        return (dx, dy) in [(2, 1), (1, 2)]


class Peao(Peca):
    def pode_mover(self, destino):
        dx = destino[0] - self.posicao[0]
        dy = abs(destino[1] - self.posicao[1])
        # Move apenas 1 pra frente e não lateralmente
        return dx == -1 and dy == 0


# Função auxiliar: converter letras e números em coordenadas
def traduz_posicao(pos):
    colunas = "ABCDEFGH"
    coluna = colunas.index(pos[0].upper())
    linha = 8 - int(pos[1])
    return (linha, coluna)


# ====== Execução do programa ======

tab = Tabuleiro()

# Criar peças de exemplo
rei = Rei("Rei", "♔", (7, 4))
rainha = Rainha("Rainha", "♕", (7, 3))
torre = Torre("Torre", "♖", (7, 0))
bispo = Bispo("Bispo", "♗", (7, 2))
cavalo = Cavalo("Cavalo", "♘", (7, 1))
peao = Peao("Peão", "♙", (6, 4))

# Colocar as peças no tabuleiro
for peca in [rei, rainha, torre, bispo, cavalo, peao]:
    x, y = peca.posicao
    tab.tabuleiro[x][y] = peca.simbolo

# Mostrar tabuleiro inicial
tab.exibir()

# Movimentos de exemplo
rei.mover(traduz_posicao("E7"), tab)
tab.exibir()

cavalo.mover(traduz_posicao("C6"), tab)
tab.exibir()

rainha.mover(traduz_posicao("D5"), tab)
tab.exibir()