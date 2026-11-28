# X11 en Linux: estado en GNOME, KDE y XFCE

*Investigación actualizada a noviembre de 2026*

---

## 1. ¿Qué es X11?

X11 (X Window System, protocolo versión 11, de 1987) es el servidor gráfico clásico de Linux y otros sistemas Unix. Funciona con un modelo **cliente-servidor**: las aplicaciones (clientes) piden al servidor que dibuje ventanas y le envían eventos de teclado y ratón.

- **Xorg**: implementación de referencia de X11.
- **Wayland**: protocolo sucesor, más sencillo y moderno, donde el compositor y el servidor gráfico son la misma pieza.
- **XWayland**: capa de compatibilidad que ejecuta aplicaciones X11 dentro de una sesión Wayland.

---

## 2. GNOME

**Estado: sesión X11 eliminada (GNOME 50).**

| Versión | Qué pasó |
|---|---|
| GNOME 49 | La sesión X11 se desactivó por defecto en tiempo de compilación |
| GNOME 50 (alfa, ene. 2026) | Mutter eliminó el backend X11 y GDM quitó su soporte X11 |
| GNOME 50 (final, mar. 2026) | Solo existe la sesión Wayland |

- XWayland se mantiene, así que las apps X11 siguen funcionando.
- Fedora 43 y Ubuntu 25.10 ya habían quitado la sesión X11 de GNOME.
- GNOME 50 es el escritorio de Ubuntu 26.04 LTS y Fedora Workstation 44.

---

## 3. KDE Plasma

**Estado: sesión X11 eliminada (Plasma 6.8, 14 de octubre de 2026).**

- Plasma 6.7 fue la última versión con sesión X11.
- Plasma 6.8 ya no ofrece sesión X11 en el inicio de sesión y se eliminó el código específico de X11.
- Más del 95 % de los usuarios de Plasma 6.6 ya usaba Wayland.
- Se mantiene XWayland, y las apps de KDE siguen funcionando en X11 en otros escritorios.
- Alternativa para quien necesite X11: distribuciones de soporte largo como AlmaLinux 9 (hasta 2032).

---

## 4. XFCE

**Estado: sigue basado en X11; Wayland en desarrollo.**

- **XFCE 4.20**: soporte inicial de Wayland, con xfwm4 sin portar.
- **xfwl4**: compositor Wayland nuevo basado en wlroots.
- **XFCE 4.22** (previsto para 2027): estabilización de Wayland, sin buscar aún paridad total con X11.
- Mantendrán compatibilidad con X11 en el futuro previsible.
- Probar la sesión Wayland: `startxfce4 --wayland` desde una TTY.

---

## 5. Comparativa

| Escritorio | Sesión X11 | Wayland | Apps X11 |
|---|---|---|---|
| **GNOME 50** | Eliminada | Única opción | Vía XWayland |
| **KDE Plasma 6.8** | Eliminada | Única opción | Vía XWayland |
| **XFCE 4.20 / 4.22** | Sigue siendo la principal | Experimental | Nativas en X11 |

---

## 6. Conclusiones

1. **GNOME y KDE ya son solo Wayland.**
2. **Las apps X11 no desaparecen**: XWayland las mantiene.
3. **XFCE es la opción más práctica** si necesitas una sesión X11 real.
4. **Xorg como servidor** seguirá empaquetado por un tiempo.

---

## 7. Fuentes

- Blog de Jordan Petridis (GNOME), Fedora Project, Phoronix, Wikipedia (Mutter)
- David Edmundson (KDE), LWN.net, It's FOSS
- Wiki de XFCE, The Register