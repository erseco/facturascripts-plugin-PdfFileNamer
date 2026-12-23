# PdfFileNamer para FacturaScripts

[![Probar en Playground](https://img.shields.io/badge/Playground-Probar%20ahora-007bff)](https://erseco.github.io/facturascripts-playground/?blueprint=https%3A%2F%2Fraw.githubusercontent.com%2Ferseco%2Ffacturascripts-plugin-PdfFileNamer%2Frefs%2Fheads%2Fmain%2Fblueprint.json)
[![Versión](https://img.shields.io/github/v/release/erseco/facturascripts-plugin-PdfFileNamer?label=versi%C3%B3n)](https://github.com/erseco/facturascripts-plugin-PdfFileNamer/releases/latest)
[![CI](https://github.com/erseco/facturascripts-plugin-PdfFileNamer/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/erseco/facturascripts-plugin-PdfFileNamer/actions/workflows/ci.yml)
[![Cobertura](https://codecov.io/gh/erseco/facturascripts-plugin-PdfFileNamer/branch/main/graph/badge.svg)](https://codecov.io/gh/erseco/facturascripts-plugin-PdfFileNamer)
[![FacturaScripts mínimo](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Ferseco%2Ffacturascripts-plugin-PdfFileNamer%2Fmain%2Ffacturascripts.ini&search=min_version%5Cs*%3D%5Cs*(%5B%5Cd.%5D%2B)&replace=%E2%89%A5%20%241&label=FacturaScripts&color=007bff)](https://facturascripts.com)

Plugin para FacturaScripts 2025.43 o superior que permite personalizar los nombres de los archivos PDF generados para cada tipo de documento comercial.

<p align="center">
  <img src=".github/screenshot.png" alt="Configuración de los patrones de nombres de PDF" width="700">
</p>

## Características

- Configura patrones personalizados para los nombres de archivos PDF
- Soporta diferentes patrones para cada tipo de documento:
  - Facturas de cliente
  - Facturas de proveedor
  - Presupuestos de cliente
  - Pedidos de cliente y proveedor
  - Albaranes de cliente y proveedor
- Tokens dinámicos que se reemplazan con datos del documento

## Requisitos

- FacturaScripts 2025.43 o superior (usa los pipes `qrSubtitleHeader` y `qrSubtitleAfterLines` de `PDFDocument`)
- PHP 8.1 o superior

## Instalación

1. Descarga el ZIP desde [Releases](../../releases/latest)
2. Ve a **Panel de Admin > Plugins** en FacturaScripts
3. Sube el archivo ZIP y activa el plugin

## Configuración

1. Ve a **Admin > Configuración > Nombres de PDF**
2. Define los patrones para cada tipo de documento
3. Guarda los cambios

## Tokens disponibles

| Token | Descripción |
|-------|-------------|
| `{code}` | Código del documento (ej: FAC2026-0001) |
| `{number}` | Número del documento |
| `{serie}` | Código de serie |
| `{date}` | Fecha del documento (YYYY-MM-DD) |
| `{year}` | Año de la fecha |
| `{month}` | Mes de la fecha (2 dígitos) |
| `{day}` | Día de la fecha (2 dígitos) |
| `{company}` | Nombre corto de la empresa |
| `{company_cif}` | CIF/NIF de la empresa |
| `{customer}` | Razón social del cliente |
| `{customer_cif}` | CIF/NIF del cliente |
| `{supplier}` | Razón social del proveedor |
| `{supplier_cif}` | CIF/NIF del proveedor |
| `{doctype}` | Tipo de documento (ej: FacturaCliente) |

## Ejemplos de patrones

| Patrón | Resultado |
|--------|-----------|
| `{company}_{code}` | MiEmpresa_FAC2026-0001 |
| `{year}/{month}/{code}_{customer}` | 2026_01_FAC2026-0001_ClienteX |
| `Factura_{code}` | Factura_FAC2026-0001 |
| `{doctype}_{number}_{date}` | FacturaCliente_1_2026-01-15 |

## Notas

- Si el patrón está vacío, se usará el nombre por defecto de FacturaScripts
- Los caracteres especiales se reemplazan automáticamente por guiones bajos
- El nombre del archivo se limita a 200 caracteres

## Desarrollo

```bash
# Iniciar contenedores Docker
make up

# Ejecutar tests
make test

# Verificar estilo de código
make lint

# Corregir estilo de código
make format

# Crear paquete ZIP
make package VERSION=1
```

## Licencia

LGPL-3.0. Ver [LICENSE](LICENSE) para más detalles.

## Autor

Ernesto Serrano <info@ernesto.es>
