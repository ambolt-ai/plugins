# Script de armado del Wrapped

Valida el JSON de insights, lo inyecta en el reproductor de `template.md` e incrusta las dos imágenes del diseño (de la carpeta `assets` de la skill) y las tipografías, si se descargaron. Uso: `build.py <data.json> <salida.html> --images <carpeta> [--fonts <carpeta>]`.

````python
"""
build.py: arma el HTML final del Wrapped.

Uso:
    python3 build.py <data.json> <salida.html> --images <carpeta> [--fonts <carpeta>]

Lee template.html (en la misma carpeta que este script), valida el JSON de insights y lo
inyecta en el template junto con las dos imágenes del diseño (ícono de GitHub y estrella
de los copos). Si se pasa una carpeta de fuentes, busca adentro las dos tipografías y las
incrusta; si no las encuentra, el HTML usa las fuentes del sistema. Imprime advertencias si algún texto es demasiado largo para el diseño,
pero igual genera el archivo (el template achica la letra).
"""
import argparse
import base64
import json
import sys
from pathlib import Path

# Marcadores de tipografía del template y el nombre del archivo que va en cada uno
# (son los nombres que traen los paquetes de npm de Fontsource)
# Marcadores de imagen del template y el PNG que va en cada uno
IMAGES = {
    "__GH_ICON_B64__": "github.png",
    "__SPARK_B64__": "spark.png",
}

FONTS = {
    "__FONT_B64__": "bricolage-grotesque-latin-opsz-normal.woff2",
    "__FONT2_B64__": "instrument-serif-latin-400-italic.woff2",
}

# Campos esperados por slide y el largo máximo recomendado de cada uno (en caracteres)
SPEC = {
    "pregunta_estupida": {"value": 90, "detail": 170},
    "titulo_random": {"value": 60, "detail": 170},
    "pedido_ambicioso": {"value": 90, "detail": 170},
    "frase_del_ano": {"value": 60, "detail": 170},
    "obsesion_72h": {"value": 50, "range": 20, "detail": 170},
    "no_perdonas": {"value": 60, "detail": 170},
    "amabilidad": {"value": 50, "detail": 170},
    "trabajo": {"value": 50, "detail": 170},
    "premio": {"value": 45, "detail": 170},
    "red_flag": {"value": 60, "detail": 170},
    "eras": {"value": 70, "detail": 170},
    "edad_mental": {"value": 20, "detail": 170},
    "cuadro": {"value": 40, "detail": 170},
    "algo_de_vos": {"value": 60, "detail": 170},
    "descripcion": {"value": 40, "detail": 200, "superpower": 60, "kryptonite": 60},
}
# Campos numéricos obligatorios
NUMERIC = {
    "amabilidad": [("level", 1, 5)],
    "trabajo": [("work", 0, 100)],
    "edad_mental": [("age", 8, 99)],
    "cuadro": [("order", 0, 2), ("trust", 0, 2)],
}


def main():
    ap = argparse.ArgumentParser(description="Arma el HTML del Wrapped.")
    ap.add_argument("data"); ap.add_argument("out")
    ap.add_argument("--images", required=True, help="carpeta con github.png y spark.png")
    ap.add_argument("--fonts", help="carpeta donde se descargaron las tipografías")
    args = ap.parse_args()
    data_path, out_path = Path(args.data), Path(args.out)
    images_dir = Path(args.images)
    fonts_dir = Path(args.fonts) if args.fonts else None
    template = Path(__file__).resolve().parent / "template.html"

    data = json.loads(data_path.read_text(encoding="utf-8"))
    slides = data.get("slides") or {}
    warnings, errors = [], []

    if data.get("lang") not in ("es", "es-tu", "en"):
        warnings.append("lang debería ser 'es', 'es-tu' o 'en'; se usa 'es'.")

    for key, limits in SPEC.items():
        s = slides.get(key)
        if s is None:
            warnings.append(f"falta '{key}': esa slide se saltea.")
            continue
        for field, max_len in limits.items():
            val = s.get(field)
            if not isinstance(val, str) or not val.strip():
                errors.append(f"{key}.{field} está vacío.")
            elif len(val) > max_len:
                warnings.append(f"{key}.{field} tiene {len(val)} caracteres (recomendado ≤ {max_len}).")

    for key, fields in NUMERIC.items():
        s = slides.get(key)
        if s is None:
            continue
        for field, lo, hi in fields:
            v = s.get(field)
            if not isinstance(v, (int, float)) or not lo <= v <= hi:
                errors.append(f"{key}.{field} tiene que ser un número entre {lo} y {hi}.")

    er = slides.get("eras")
    if er is not None and (not isinstance(er.get("eras"), list) or not 3 <= len(er["eras"]) <= 4):
        errors.append("eras.eras tiene que tener 3 o 4 eras {label, months}.")

    em = slides.get("edad_mental")
    if em is not None and (not isinstance(em.get("proofs"), list) or len(em["proofs"]) != 3):
        errors.append("edad_mental.proofs tiene que tener exactamente 3 pruebas.")

    sp = slides.get("starter_pack")
    if sp is None:
        warnings.append("falta 'starter_pack': el cierre sale sin starter pack.")
    elif not isinstance(sp.get("items"), list) or len(sp["items"]) != 4:
        errors.append("starter_pack.items tiene que tener exactamente 4 elementos.")

    am = slides.get("amabilidad")
    if am is not None:
        if not isinstance(am.get("rudest"), str) or not am["rudest"].strip():
            warnings.append("amabilidad.rudest está vacío: el slide sale sin la frase de fondo.")
        for f in ("rude_quotes", "nice_quotes"):
            q = am.get(f)
            if q is not None and (not isinstance(q, list) or len(q) > 2):
                errors.append(f"amabilidad.{f} tiene que ser una lista de 1 o 2 citas.")
            for item in (q or []):
                if isinstance(item, str) and len(item) > 60:
                    warnings.append(f"amabilidad.{f}: una cita tiene {len(item)} caracteres (recomendado ≤ 60).")

    for w in warnings:
        print("AVISO:", w)
    if errors:
        for e in errors:
            print("ERROR:", e)
        sys.exit(1)

    # Inyección segura: evita que un "</script>" dentro de los textos rompa el HTML
    payload = json.dumps(data, ensure_ascii=False).replace("</", "<\\/")
    html = template.read_text(encoding="utf-8")
    if "__WRAPPED_DATA__" not in html:
        sys.exit("ERROR: el template no tiene el marcador __WRAPPED_DATA__.")
    html = html.replace("__WRAPPED_DATA__", payload, 1)

    # Imágenes del diseño: se incrustan en base64 para que el HTML sea un solo archivo
    for marker, name in IMAGES.items():
        img = images_dir / name
        if not img.is_file():
            sys.exit(f"ERROR: no encontré {img}. Pasá en --images la carpeta assets de la skill.")
        html = html.replace(marker, base64.b64encode(img.read_bytes()).decode())

    # Tipografías: se incrustan en base64 para que el HTML sea un solo archivo autónomo.
    # Si falta alguna, se saca su @font-face y el diseño cae en las fuentes del sistema.
    for marker, name in FONTS.items():
        found = sorted(fonts_dir.rglob(name)) if fonts_dir and fonts_dir.is_dir() else []
        if found:
            html = html.replace(marker, base64.b64encode(found[0].read_bytes()).decode())
        else:
            html = "\n".join(l for l in html.split("\n") if marker not in l)
            print(f"AVISO: no encontré {name}; el Wrapped usa la fuente del sistema en su lugar.")
    out_path.write_text(html, encoding="utf-8")
    print(f"OK: {out_path} ({out_path.stat().st_size // 1024} KB)")


if __name__ == "__main__":
    main()

````
