# midia-publica-redes

Imagens **já aprovadas** pelas Redes da Seamark para publicação no Instagram
(@solocommodities e @seamarkbr). A API do Instagram só publica imagem em endereço
HTTPS público. Por isso as imagens ficam aqui, e a etapa 73 do `fabrica-infra` as publica.

## Regras (Bruno, fabrica-infra#427, 03/12/2026)

- Só imagens **já aprovadas**. Nada de sistema, código, configuração, rascunho,
  versão não aprovada ou dado de cliente.
- O endereço usado na publicação é fixado por **commit** e **sha256**:
  `https://raw.githubusercontent.com/Seamark-Sistemas/midia-publica-redes/<commit de 40 hex>/imagens/<sha256>.jpg`.
  Endereço por ramo (`main`) ou tag não é aceito pela publicação.
- Toda mudança entra por **PR**. Ninguém empurra direto em `main`; o coordenador da Infra
  revisa e mescla.
- Cada arquivo é `imagens/<sha256 do próprio arquivo>.jpg`, JPEG sem metadados
  (EXIF, GPS, XMP, IPTC, comentários e miniaturas removidos).
- Não crie ramo nem tag com nome de 40 caracteres hexadecimais: deixaria o endereço ambíguo.
- Não reescreva o histórico nem force push: uma peça agendada aponta para um commit.
- Tudo aqui é público a partir do merge, inclusive antes da data da publicação.

## Como uma imagem entra

Pela ferramenta da fábrica, `scripts/midia-publica/midia_aprovada.py` do `fabrica-infra`:

1. `preparar` confere o JPEG contra a lista de aprovadas indicada pelas Redes (nome,
   sha256 e o comentário da aprovação), remove os metadados, grava `imagens/<sha256>.jpg`
   num ramo `midia/...` e abre o PR aqui.
2. O coordenador da Infra confere e mescla.
3. `endereco` gera o endereço fixo no commit de `main`, que vai para a peça da agenda.

## Remoção

Para tirar uma imagem, abra um PR que apague o arquivo. Os commits antigos continuam
acessíveis pelo endereço fixo; se a imagem não puder continuar pública, avise a Infra.
