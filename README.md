# Robô Tupiniquim - Sequencial
Projeto
Desenvolvido durante o curso Fullstack da Academia do Programador

## Introdução
Especificação A Agência Espacial Brasileira (AEB) contratou a Academia do Programador para desenvolver o software de guia do Robô Tupiniquim I, que fará análises em Marte. O robô explorará uma área retangular dividida em um grid.

## Sobre o Sistema

## Posição e Orientação:
A posição do robô é dada por coordenadas (X, Y) e uma letra que representa a direção para onde ele está olhando (Norte, Sul, Leste, Oeste).

## Comandos:
A AEB envia strings de comando simples (E, D, M):
E (Esquerda) e D (Direita) fazem o robô virar 90 graus, sem sair do lugar.
M (Mover) move o robô uma posição no grid para frente, mantendo a direção.

## Como utilizar
Clone o repositório ou baixe o código fonte.

Abra o terminal ou o prompt de comando e navegue até a pasta raiz

Utilize o comando abaixo para restaurar as dependências do projeto.

dotnet restore
Para executar o projeto compilando em tempo real

dotnet run --project RoboTupiniquim.ConsoleApp
Requisitos
.NET 10.0 SDK