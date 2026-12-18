# Sistema de Relatório Mensal de Atividades Docentes - PPGDR FACCAT

Aplicativo web estático para registro mensal das atividades docentes do Programa de Pós-Graduação em Desenvolvimento Regional (PPGDR) da FACCAT.

## Características
- Formulário estruturado com listas dinâmicas
- Geração automática de PDF profissional
- Salvamento automático de rascunho (localStorage)
- Logo institucional embutida
- Alinhado aos critérios da Área PLURD (CAPES)
- Totalmente client-side (sem backend)

## Envio para a Coordenação

Ao clicar em **“Gerar PDF e Enviar para a Coordenação”**:

1. O PDF é baixado automaticamente para o docente.
2. O e-mail do Gmail (ou cliente de e-mail padrão) é aberto já preenchido com:
   - Destinatário: `mestradodr@faccat.br`
   - Assunto com nome do docente e período
   - Corpo completo com todos os dados do relatório

O docente só precisa revisar e clicar em **Enviar**.  
Nenhuma configuração, cadastro ou chave é necessária.

1. Crie um repositório no GitHub e envie esta pasta (ou apenas os arquivos `index.html` e `vercel.json`).
2. No Vercel, importe o repositório.
3. Framework Preset: **Other** (ou Static).
4. Deploy.

Ou use o Vercel CLI:

```bash
npm i -g vercel
cd ppgdr-relatorio
vercel
```

## Uso local
Abra o arquivo `index.html` diretamente no navegador.

## Arquivos
- `index.html` — aplicativo completo (logo embutida)
- `vercel.json` — configuração de deploy
- `logo_ppgdr.png` — logo original (opcional, já embutida)
