# Lab 01 - Ambiente

## Objetivo
Montar o ambiente de Active Directory que será usado nos próximos labs.

## Ambiente
| Máquina | Função | Sistema |
|---|---|---|
| SRV-AD01 | Controlador de domínio | Windows Server 2022 |
| TI-NOTE-01 | Cliente | Windows 11 |

Domínio: `lab.local`

## 1. Servidor no domínio
O SRV-AD01 é o controlador do domínio lab.local.

![Servidor](prints/01-dominio.png)

## 2. Estrutura de OUs
Organizei o domínio em OUs: RH (com sub-OUs de Usuários e Computadores), Computadores, Usuários e Desligados.

![OUs](prints/02-ous.png)

## 3. Usuários
Usuários criados na OU RH > Usuários.

![Usuários](prints/03-usuarios.png)

## 4. Computador no domínio
O TI-NOTE-01 está na OU RH > Computadores.

![Computador](prints/04-computador.png)

## 5. Login de usuário do domínio
Login no Windows 11 com um usuário do domínio. O `hostname` mostra a máquina e o `whoami` mostra o usuário.

![Cliente](prints/05-cliente.png)

## Problema encontrado: relação de confiança com o domínio

**Chamado:** usuário não consegue logar no computador. Aparece "A relação fidedigna entre esta estação de trabalho e o domínio principal falhou".

![Erro](prints/erro-confianca-01.png)

**Causa:** a senha da conta do computador ficou diferente da registrada no AD, e o domínio deixou de confiar na máquina.

**Solução:**
1. Entrei no computador como administrador.
2. Abri o PowerShell como administrador e rodei:
   ```powershell
   Test-ComputerSecureChannel -Repair
   ```
3. O resultado foi `True`. Reiniciei e o login do usuário voltou a funcionar.

![Reparo](prints/erro-confianca-02.png)

## O que aprendi
- Como o AD organiza usuários e computadores em OUs
- O que é a conta de computador e como a relação de confiança funciona
- Como diagnosticar e reparar o canal seguro com PowerShell
