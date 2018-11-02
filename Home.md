MVP:
- Create .envadmin in user's home directory for local configs.
- Allow user to specify git repo.
- Create & push git key.
- Allow user to create/delete/update namespaces.
- Allow users to create/delete/update variations.
- Allow user to create/delete/update variables
- Allow user to export to shell session.
- Allow user to export to a bash script.
- Allow user to export to file via Jinja.

Architecture:
- CLI using [click](https://github.com/pallets/click)
- Generate encryption key using [cryptography](https://cryptography.io/en/latest/)
- Use [gitsecret](https://github.com/ivanklee86/gitsecret) to save key in repo.
- Store encryption key locally with [keyring](https://pypi.org/project/keyring/)
- Store variables using [tinydb](https://github.com/msiemens/tinydb)
- Template with [jinja](http://jinja.pocoo.org/)
- File lock with [py-filelock](https://github.com/benediktschmitt/py-filelock)