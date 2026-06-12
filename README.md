# check-line-CRT-MX

Plugin de [Claude Code](https://code.claude.com) que agrega el comando
`/check-line`, el cual consulta automáticamente todas las plataformas de
vinculación de las compañías telefónicas listadas por la [CRT
(México)](https://portal.crt.gob.mx/plataformas-de-consulta-de-las-companias-telefonicas)
para verificar si existen líneas registradas a una CURP dada.

## Instalación

```
/plugin marketplace add <tu-usuario>/check-line-CRT-MX
/plugin install check-line@check-line-crt-mx
```

## Uso

```
/check-line:check-line <CURP> [correo]
```

- `<CURP>`: CURP a consultar (obligatorio).
- `[correo]`: correo electrónico a usar en plataformas que lo requieran
  junto con la CURP (opcional). Las plataformas que requieran correo y no
  se proporcione quedarán marcadas como BLOQUEADAS.

### Ejemplo

```
/check-line:check-line ABCD123456HEFGHI09 correo@ejemplo.com
```

## Requisitos

- Claude Code con el MCP de **chrome-devtools** configurado (el comando lo
  usa para navegar y consultar cada plataforma).

## Caché de plataformas

`plugins/check-line/commands/check-line-cache/` contiene, para cada una de
las 59 plataformas únicas, **cómo** consultarla (URL, selectores o endpoint
de API), no resultados de consultas concretas. Esto evita tener que
re-descubrir el formulario de cada plataforma en cada ejecución.

## Privacidad

La CURP y el correo proporcionados son información personal y solo se usan
para llenar los formularios de las plataformas oficiales de la CRT. El
comando no almacena, registra ni envía esta información a ningún otro
destino.

## Captcha

Si una plataforma muestra un CAPTCHA, el comando **no** intenta resolverlo
de forma automática: la marca como BLOQUEADA y te pide resolverlo
manualmente desde el link proporcionado.

## Licencia

MIT — ver [LICENSE](LICENSE).
