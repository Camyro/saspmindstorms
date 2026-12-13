# USB Formatter | C1 Studios

Ferramenta para Windows que formata pendrives USB em **FAT32, com uma única partição ocupando todo o disco**, preservando o esquema original (MBR/GPT) e atribuindo uma letra automaticamente.

## Funcionalidades

- Compatibilidade com impressoras 3D, TVs, autorrádios e dispositivos legados.
- Suporte a discos MBR e GPT.
- Remoção de partições ocultas, corrompidas ou múltiplas.
- Criação de uma única partição com espaço máximo disponível.
- Formatação FAT32 com clusters de 4 KB.
- Identificação automática de pendrives USB.

## Processo de formatação

1. **Limpeza:** remove partições e dados existentes, com fallback para `diskpart clean`.
2. **Inicialização:** preserva o esquema original MBR ou GPT.
3. **Particionamento:** cria uma única partição utilizando todo o espaço disponível.
4. **Formatação:** aplica FAT32 com o rótulo `CREALITY`.
5. **Validação:** atribui uma letra de unidade e verifica a estrutura final.

## Segurança

- Opera exclusivamente em discos USB.
- Bloqueia discos do sistema e de inicialização.
- Impede operações em discos offline ou somente leitura.
- Verifica o número de série do dispositivo.
- Valida o resultado antes de confirmar o sucesso.
- Exige privilégios de Administrador.

## Requisitos

- Windows 10 ou 11.
- PowerShell 5.1 ou superior.
- Permissões de Administrador.
- Pendrive USB conectado.

## Como utilizar

1. Baixe `USB-Formatter.ps1` e `USB-Formatter.bat`.
2. Execute o arquivo `.bat` e autorize o UAC.
3. Clique em **Atualizar lista**.
4. Selecione o pendrive.
5. Clique em **FORMATAR PENDRIVE SELECIONADO**.
6. Confirme a operação e aguarde a conclusão.

## Estrutura

```text
USB-Formatter-Final/
├── USB-Formatter.bat
├── USB-Formatter.ps1
└── README.md
```

## Observações

- A formatação apaga permanentemente todos os dados do dispositivo.
- O rótulo padrão é `CREALITY`.
- O limite nativo do Windows para formatação FAT32 é de 32 GB.
- Discos maiores podem exigir ferramentas externas.

## Tecnologias

PowerShell, Windows Forms e ferramentas nativas de gerenciamento de discos, incluindo `Get-Disk`, `Clear-Disk`, `New-Partition` e `Format-Volume`.

## Licença

MIT License. Uso, modificação e distribuição permitidos.

**C1Studios** | Ferramenta desenvolvida para formatação de mídias USB utilizadas em impressoras 3D e dispositivos embarcados.
