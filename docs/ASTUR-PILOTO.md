# Prueba piloto de Harness² — 19/12/2026

## Estado verificado

Repositorio base: google-research/harness2, commit `6868817518876de8fd170c6a8354daca273b6191`.
En un entorno Linux aislado con Python 3.12.16 se recuperaron 43 archivos del paquete y se comprobaron sus hashes Git. La compilación de Python y la demostración determinista en ambos modos fueron satisfactorias:

- 2 tareas completadas; 0 fallos.
- 28 ejecuciones y 32 llamadas al editor simulado.
- El segundo ejercicio recuperó una entrada de aprendizaje de cada modo.
- No se proporcionaron credenciales de modelos ni se realizaron llamadas de IA de pago.

Este ensayo ejecutó el módulo directamente desde el código fuente; no equivale a una instalación validada en un servidor persistente ni a una prueba con modelos reales.

## Instalación piloto en Linux

Usar una cuenta dedicada sin privilegios, sin acceso a repositorios privados, claves SSH, bases de datos ni servicios de producción. Requisitos: Git, uv y Python 3.12. No ejecutar como root. No habilitar servicios públicos.

```bash
git clone https://github.com/guilletaka/harness2.git "$HOME/harness2"
cd "$HOME/harness2"
git checkout --detach 6868817518876de8fd170c6a8354daca273b6191
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -e '.[render]'
mkdir -p .pilot-home
env -i HOME="$PWD/.pilot-home" PATH="$PWD/.venv/bin:/usr/bin:/bin" \
  .venv/bin/harness2-demo --output runs/demo --k 2
cat runs/demo/demo.json
```

Si ya existe el directorio, verificar primero su origen y su estado; no sobrescribirlo. Confirmar 2 tareas y 0 fallos. La ejecución local verificada no necesitó credenciales.

## Fases posteriores (no habilitadas)

1. Preparar un entorno aislado por proyecto y una tarea de prueba sintética.
2. Configurar un proveedor de modelos con permisos y presupuesto mínimos; seguir docs/SETUP.md y mantener credenciales fuera de GitHub.
3. Evaluar coste, calidad y seguridad; Codex en el harness upstream ejecuta con el sandbox deshabilitado. No conectar con datos o producción hasta disponer de aislamiento externo, permisos mínimos y revisión.
4. Promover solo configuraciones validadas; conservar artefactos y aprendizajes separados por proyecto. No desplegar automáticamente cambios de agentes.

Estado: pendiente de ejecutar en el servidor persistente. El código upstream en main no se modifica.
