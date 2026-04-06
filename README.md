# jogo---Pedra-papel-e-tesoura
Jogo simples de pedra, papel e tsoura
from random import randint
print('_*'*30)
print('Opções:')
print('1- pedra')
print('2- papel')
print('3- tesoura')
print('_*'*30)

jogador = int(input('Escolha uma opção:'))
pc = randint(1,3)
print('Você escolheu a opção: {} e o computador escolheu: {}'.format(jogador, pc))

if jogador == pc:
    print('Empate!')
elif (jogador == 1  and pc == 3 ) or \
     (jogador == 2 and pc == 3 ) or \
     (jogador == 3 and pc == 2):
    print('Você ganhou, PARABÉNS!')
else:
 print('Computador ganhou!')
print('-='*30)
