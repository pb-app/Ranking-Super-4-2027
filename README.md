# Ranking-Super-4-2027 (ambiente de teste)

Cópia do app **Confra & Play** (v68 do repositório `Ranking-Super-4`) para desenvolver a versão 2027:
cadastro/login de atletas, perfil editável e inscrição pelo próprio atleta.

- Usa um projeto Firebase **separado** (`confra-play-2027`): nenhum dado do app oficial é alterado aqui.
- Mostra a faixa azul "VERSÃO DE TESTE 2027" no topo.
- Para trazer correções do app oficial, copie as alterações do repositório `Ranking-Super-4` (pb-app).

## Contas (Fase 1)
- **Atleta:** cria conta (Google ou e-mail/senha) e edita o próprio perfil em "Minha conta" (nome, apelido, foto) — coleção `atletas/{uid}`.
- **Organizador:** qualquer conta que tenha o documento `admins/{uid}` no Firestore. Para liberar alguém: entre com a conta, abra "Minha conta" → copie o código (UID) → no console do Firebase crie o documento `admins/<UID>` (pode ter um campo `ativo: true`).
- As regras de segurança estão em `firestore.rules` e `database.rules.json` (colar no console ou publicar com `firebase deploy --only firestore:rules,database`).

## Fase 2: vínculo com o ranking e inscrição online
- **Vínculo:** em "Minha conta" o atleta escolhe (ou digita) o nome dele no ranking → fica *pendente* até o organizador aprovar em **👥 Atletas**. Ao aprovar, a foto do atleta é copiada para o jogador no ranking (e há o botão "Sincronizar fotos").
- **Telefone:** salvo em `atletasPrivado/{uid}`; só o próprio atleta e o organizador leem.
- **Inscrição online:** no painel *Inscritos* de cada torneio o organizador abre as inscrições e define **prazo** e **vagas**. O atleta com vínculo aprovado clica em "Quero me inscrever" → a solicitação (`campeonatos/{id}/solicitacoes/{uid}`) fica *pendente* até o organizador **Confirmar** (vira inscrito) ou **Recusar**.
- As regras do Firestore agora são explícitas (sem curinga público): coleção nova precisa de regra nova em `firestore.rules`. Publicar o arquivo inteiro no console (Firestore → Regras).
- O Backup JSON do app oficial não inclui `atletas`, `vinculos` nem `solicitacoes`.
