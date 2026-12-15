# Guia de Contribuição

Obrigado por considerar contribuir com este projeto!

## Como contribuir

1. Faça um fork do repositório.
2. Crie uma branch para sua feature ou correção (`git checkout -b minha-feature`).
3. Faça suas alterações e commit (`git commit -am 'Minha contribuição'`).
4. Faça push para sua branch (`git push origin minha-feature`).
5. Abra um Pull Request detalhando suas mudanças.

## Padrão de código

- Siga as boas práticas de Bash e Python.
- Documente funções e scripts.
- Teste suas alterações antes de enviar.

## Relato de bugs

Abra uma issue descrevendo o problema, passos para reproduzir e ambiente.

## Dúvidas

Abra uma issue ou entre em contato pelo e-mail do autor.

## Git hooks

The git hooks of this repository are in `tools/hooks/`. Enable them once per clone:

```bash
git config core.hooksPath tools/hooks
```

- `commit-msg` checks the commit message (Conventional Commits, first line up to 72 characters).
- `pre-commit` and `pre-push` run `tools/hooks/client_data_guard.py`, which refuses commits and pushes that carry
  data of the environments where the tools run (addresses, host names, internal identifiers) or package and image
  files. The patterns are kept outside the repository; the header of the guard explains where they are read from.
- Fictitious examples accepted by this repository are listed in `tools/hooks/client-data-allow.txt`.
- Material that must not be published goes to `internal/`, which git ignores.

Tests of the hooks and of the tracked files:

```bash
python3 -m unittest tests.test_hook_commit_msg tests.test_client_data_guard tests.test_client_data -v
```
