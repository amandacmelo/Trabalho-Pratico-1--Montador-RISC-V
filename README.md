# Montador RISC-V

Montador (*assembler*) em Python que traduz instruções assembly RISC-V para código de máquina de 32 bits.

## Instruções aceitas

| Tipo | Instruções |
|---|---|
| R | `add` `sub` `and` `or` `xor` `sll` `srl` |
| I | `addi` `andi` `ori` `xori` `lb` `lh` `lw` |
| S | `sb` `sh` `sw` |
| SB | `beq` `bne` `bge` |
| Pseudoinstruções | `li` `mv` `not` `neg` |

## Como rodar

Precisa apenas do Python 3, sem bibliotecas externas.

```bash
# mostra o resultado no terminal
python main.py entrada_1.asm

# salva o resultado em um arquivo
python main.py entrada_1.asm -o saida.txt
```

## Exemplo

| Assembly | Código de máquina |
|---|---|
| `add x2, x0, x1` | `00000000000100000000000100110011` |
| `andi x2, x1, 16` | `00000001000000001111000100010011` |
| `addi x3, x2, -243` | `11110000110100010000000110010011` |

## Como funciona

1. Lê o arquivo linha por linha e separa a instrução dos operandos.
2. Identifica o tipo da instrução e busca os campos `opcode`, `funct3` e `funct7`.
3. Converte registradores para binário e imediatos para complemento de dois.
4. Junta os campos na ordem definida pelo formato da instrução.

## Limitações

- Os desvios (`beq`, `bne`, `bge`) aceitam só deslocamento numérico, sem rótulos (*labels*).
- Desvios com deslocamento negativo ainda não são codificados corretamente.
- Registradores devem ser escritos como `x0` a `x31`.

## Contexto

Trabalho prático da graduação em Ciência da Computação, UFV - Campus Florestal (2024).

Li
cença MIT.
