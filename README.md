# Mango Gerbil

Gerbil administra interfaces y pares de WireGuard en Linux mediante una API HTTP. Es el componente de Mango que retransmite tráfico entre Newt y Olm.

Este proyecto deriva de [fosrl/gerbil](https://github.com/fosrl/gerbil), desarrollado por Fossorial, Inc., y se distribuye bajo la licencia [AGPL-3.0](LICENSE). Mango es un proyecto independiente, sin afiliación con Fossorial, Inc.

## Compilación

En Linux, instala la versión de Go indicada en [`.go-version`](.go-version) y ejecuta:

```sh
go build -o gerbil .
```

Con GNU Make, `make go-build-release` genera los binarios para Linux amd64 y arm64 en `bin/`.

Los binarios se publican en [GitHub Releases](https://github.com/MagnoDaza/mango-gerbil/releases), y la imagen se distribuye en `ghcr.io/magnodaza/mango-gerbil`.
