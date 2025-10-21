# linux-embedded-starter
Personal guide to creating minimal Linux images with Buildroot and QEMU.

# **Buildroot Sencillo - Guía Paso a Paso**

Te voy a enseñar a crear un buildroot **mínimo** y fácil de entender:

## **Paso 1: Preparación del Entorno**

```bash
# En tu terminal (Ubuntu/Linux)
sudo apt update
sudo apt install -y build-essential git wget libssl-dev

# Crear directorio de trabajo
mkdir mi-buildroot-sencillo
cd mi-buildroot-sencillo
```

## **Paso 2: Descargar Buildroot**

```bash
# Descargar versión estable (ligera)
wget https://buildroot.org/downloads/buildroot-2023.02.4.tar.gz
tar -xzf buildroot-2023.02.4.tar.gz
cd buildroot-2023.02.4
```

## **Paso 3: Configuración Mínima**

```bash
# Ejecutar configuración
make menuconfig
```

**Dentro de menuconfig, configurar SOLO esto:**

```
Target options → 
    Target Architecture = x86_64
    Target Architecture Variant = x86-64

Toolchain →
    C library = musl (más pequeño)

System configuration →
    [*] Enable root login with password
        Root password = "123456" (o la que quieras)
    
Kernel →
    [ ] Linux Kernel (DESMARCAR - usaremos kernel por defecto)

Filesystem images →
    [*] ext2/3/4 root filesystem
```

**Salir guardando** (Yes → Save → Exit)

## **Paso 4: Compilar**

```bash
# Compilar (tarda ~15-30 minutos)
make -j4
```

**¿Qué está haciendo Buildroot?**
- Descargando herramientas de compilación
- Compilando un Linux mínimo
- Creando sistema de archivos

## **Paso 5: Ver Resultados**

```bash
# Ver qué se generó
ls output/images/
# Deberías ver: rootfs.ext2
```

## **Paso 6: Ejecutar en QEMU**

```bash
# Ejecutar la imagen en QEMU
qemu-system-x86_64 \
    -kernel output/images/bzImage \
    -drive file=output/images/rootfs.ext2,format=raw \
    -append "root=/dev/sda console=ttyS0" \
    -nographic \
    -m 512M
```

## **Paso 7: ¡Probar tu Sistema!**

Una vez en QEMU, verás:
```bash
# Prompt de login
buildroot login: root
Password: 123456

# ¡Estás dentro de TU Linux!
# Comandos disponibles:
ls
cd /
cat /etc/os-version
echo "Hola Mundo"
```

## **Paso 8: Salir de QEMU**

```bash
# Para salir de QEMU
Ctrl + A, luego X
```

---

## **Archivo de Configuración Automático**

Si quieres evitar `menuconfig`, crea este archivo:

**`.config`** (en la carpeta buildroot-2023.02.4/)
```
BR2_x86_64=y
BR2_ROOTFS_POST_BUILD_SCRIPT=""
BR2_ROOTFS_POST_IMAGE_SCRIPT=""
BR2_ROOTFS_POST_SCRIPT_ARGS=""
BR2_PACKAGE_BUSYBOX=y
BR2_TARGET_ROOTFS_EXT2=y
BR2_TARGET_ROOTFS_EXT2_4=y
```

Luego solo ejecuta: `make oldconfig && make -j4`

---

## **¿Qué lograste?**

1. ✅ **Buildroot** compiló un Linux mínimo
2. ✅ **Generó** una imagen completa (`rootfs.ext2`)
3. ✅ **QEMU** ejecutó tu sistema personalizado
4. ✅ **Tienes** un Linux funcional de ~50MB (vs Ubuntu 2GB)

## **Próximos Pasos (Opcional):**

```bash
# Para personalizar más:
make menuconfig
# Añadir: Network, SSH, tus programas, etc.
```

**¡Felicidades! Has creado y ejecutado tu primer Linux embebido.** 🎉

¿Quieres que te explique cómo añadir algún programa específico o personalizar algo más?
