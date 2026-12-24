# CyberLab Academy — versão 2.0

Plataforma local de estudos em HTML, CSS e JavaScript, com acesso por perfil.

## Como executar
1. Extraia o ZIP.
2. Abra a pasta `CyberLab_Academy`.
3. Abra `index.html` no navegador ou use o Live Server no VS Code.
4. Entre com uma das contas demonstrativas abaixo.

## Contas demonstrativas
- Administrador: usuário `admin` | senha `CyberLab@2026`
- Cliente: usuário `cliente` | senha `Cliente@2026`

O administrador pode cadastrar livros PDF, adicionar questões de múltipla escolha e criar/remover contas de clientes. Clientes podem visualizar e baixar os livros e responder aos questionários.

## Biblioteca
- Upload de PDF e imagem de capa.
- Cadastro de título, autor, categoria e descrição.
- Leitura incorporada no navegador (o visualizador PDF do navegador permite navegar pelas páginas).
- Download do arquivo PDF.
- Armazenamento local dos arquivos via IndexedDB.

## Limitações importantes
Esta é uma versão local demonstrativa, sem servidor ou banco de dados compartilhado. Contas, senhas e cadastros ficam no navegador; os arquivos ficam no IndexedDB daquele navegador e computador. Portanto, clientes em outros dispositivos não verão os mesmos livros/contas e a autenticação não é adequada para proteger conteúdo comercial. Para disponibilizar a clientes reais pela internet, será necessário backend com banco de dados, autenticação segura, armazenamento de arquivos e controle de permissões.

Use somente livros próprios, de domínio público ou com autorização de distribuição.
