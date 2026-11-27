# Address Corrector

Módulo Python simples para corrigir endereços, substituindo `\` por `/`.

## Instalação

```bash
pip install corretor_de_endereco
```

## Uso

```python
from corretor_de_endereco import substituicao

endereco = "C:\\Users\\MeuUsuario\\Desktop"
endereco_corrigido = substituicao(endereco)
print(f"Endereço original: {endereco}")
print(f"Endereço corrigido: {endereco_corrigido}")
```

## Instalação local (desenvolvimento)

```bash
git clone https://github.com/eduardopetrocchi/address-corrector.git
cd address-corrector
pip install -r requirements.txt
```

## Contribuições

Contribuições são bem-vindas! Abra uma issue ou envie um pull request.

## Licença

Distribuído sob a [MIT License](LICENSE).

## Autor

[Eduardo Petrocchi](https://github.com/eduardopetrocchi)
