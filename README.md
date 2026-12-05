def pedir_numero(mensaje, tipo=float, solo_enteros=False):
    
    while True:
        texto = input(mensaje).strip().replace(",", ".")
        try:
            valor = int(texto) if solo_enteros else float(texto)
        except ValueError:
            print("  ✗ Entrada inválida: escribe solo números (sin letras).")
            continue
        if valor != valor or valor in (float("inf"), float("-inf")):
            print("  ✗ Escribe un número finito.")
            continue
        if valor <= 0:
            print("  ✗ El valor debe ser mayor que cero (sin negativos ni cero).")
            continue
        return valor


def calcular_cuota(monto, tasa_mensual, meses):
    return monto * tasa_mensual / (1 - (1 + tasa_mensual) ** -meses)

def generar_tabla(monto, tasa_mensual, meses):
    cuota = calcular_cuota(monto, tasa_mensual, meses)
    saldo = monto
    filas = []
    for mes in range(1, meses + 1):
        interes = saldo * tasa_mensual
        abono = cuota - interes
        if mes == meses:  
            abono = saldo
            cuota_mes = abono + interes
        else:
            cuota_mes = cuota
        saldo -= abono
        filas.append((mes, cuota_mes, interes, abono, max(saldo, 0.0)))
    return cuota, filas


def mostrar_tabla(filas):
    encabezado = (f"{'Mes':>4} | {'Cuota':>14} | {'Interés':>14} | "
                  f"{'Abono a Capital':>16} | {'Saldo Restante':>16}")
    print("\n" + encabezado)
    print("-" * len(encabezado))
    for mes, cuota, interes, abono, saldo in filas:
        print(f"{mes:>4} | {cuota:>14,.2f} | {interes:>14,.2f} | "
              f"{abono:>16,.2f} | {saldo:>16,.2f}")
    print("-" * len(encabezado))


def main():
    print("===============================================")
    print("        SIMULADOR BANCARIO DE PRÉSTAMOS")
    print("===============================================")
    try:
        monto = pedir_numero("Monto del préstamo: ")
        tasa_anual = pedir_numero("Tasa de interés anual (%): ")
        meses = pedir_numero("Plazo en meses: ", solo_enteros=True)
    except (KeyboardInterrupt, EOFError):
        print("\nPrograma finalizado por el usuario.")
        return

    tasa_mensual = tasa_anual / 100 / 12
    cuota, filas = generar_tabla(monto, tasa_mensual, meses)

    total_intereses = sum(f[2] for f in filas)
    total_pagado = sum(f[1] for f in filas)

    print(f"\nCuota mensual fija: {cuota:,.2f}")
    mostrar_tabla(filas)
    print(f"Total pagado:       {total_pagado:,.2f}")
    print(f"Total de intereses: {total_intereses:,.2f}")
    print(f"Capital devuelto:   {monto:,.2f}")


if __name__ == "__main__":
    main()
