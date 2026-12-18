<img alt="Icono de Easy Anti-Cheat (2008)" height="100px" src="https://static.wikia.nocookie.net/logopedia/images/4/4d/Easy_Anti-Cheat_(EasyAntiCheat)_2008_Icon.png"/>

# Linux Easy-EAC

Scripts que simplifican el proceso de configuración inicial—y, opcionalmente, su posterior reversión—de **Easy Anti-Cheat Linux v2** en Ubuntu ≤ 26.04 o distribuciones derivadas, tales como Linux Mint. Ideal para quienes prefieren no escribir comandos complicados en la terminal.

💡 **Nota:** Ambos scripts fueron testeados en una computadora con **Linux Mint 22.3**, una distribución basada en Ubuntu 24.04.

## Configuración rápida

**Recomendada**. Permite ejecutar cualquiera de los scripts **con un solo comando** desde una terminal.

#### 🧑‍💻 Opción 1: Aplicar la configuración requerida por EAC v2
`curl -fsS https://raw.githubusercontent.com/arielmachini/Linux-Easy-EAC/refs/heads/main/eac-activar.sh | sudo bash`

#### 🗑️ Opción 2: Revertir los cambios realizados
`curl -fsS https://raw.githubusercontent.com/arielmachini/Linux-Easy-EAC/refs/heads/main/eac-desactivar.sh | sudo bash`

## Configuración manual

1. Descargar la última versión de los scripts: [github.com/arielmachini/Linux-Easy-EAC-Setup/releases/latest](https://github.com/arielmachini/Linux-Easy-EAC-Setup/releases/latest)
2. Descomprimir el archivo *.tar.gz* y abrir una terminal **dentro del directorio** donde se encuentran los scripts
3. Ejecutar el script deseado **como superusuario**:
    - **Para aplicar la configuración requerida por EAC v2:** `sudo ./eac-activar.sh`
    - **Para revertir los cambios realizados:** `sudo ./eac-desactivar.sh`
4. **Reiniciar** la computadora para que los cambios se vean reflejados

### Importante

- Para poder ejecutarlos, los scripts deben tener **permiso de ejecución**. En muchas distribuciones, esto se puede verificar fácilmente:
    1. Haciendo clic derecho sobre el script que se desea ejecutar
    2. Haciendo clic en "Propiedades"
    3. Navegando a donde dice "Permisos"
    - **Opción más rápida:** Abrir una terminal **dentro del directorio** donde están los scripts y poner `chmod +x ./eac-*.sh`. Esto da permiso de ejecución a los dos scripts
