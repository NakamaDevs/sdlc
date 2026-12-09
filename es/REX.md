# REX

Preguntas y respuestas opcionales para supervisar agentes desde un teléfono con Rex y Moshi.

Use [REMOTE-ACCESS.md](REMOTE-ACCESS.md) para el modelo de acceso y [HERDR.md](HERDR.md) para el perfil de Herdr.
Esta guía registra las versiones Rex 1.0.1, moshi-hook 0.4.77 y Herdr 0.9.1. Verifique cada comando con la ayuda instalada.

## P: ¿Qué problema resuelve este perfil?

Una persona inicia agentes en uno o más hosts y después se aleja del escritorio. Los agentes continúan. El teléfono muestra una notificación cuando un agente termina, falla o necesita una aprobación.

El perfil usa dos herramientas con funciones separadas:

| Parte | Se ejecuta en | Función |
| --- | --- | --- |
| Servidor Rex | Cada host | Mantiene activas las sesiones, las tabs y los panes. Los restaura después de un reinicio. |
| Cliente Rex | Mac, iPhone, iPad, CLI | Muestra las sesiones de uno o más servidores. |
| `moshi-hook` | Cada host | Recibe los eventos de los hooks de los agentes. Los envía a Moshi. Lee y controla los panes de Rex para el teléfono. |
| App Moshi | Teléfono | Muestra la bandeja de entrada, las notificaciones push, las aprobaciones y una vista de terminal. |

Rex no envía notificaciones push a un teléfono. La documentación de Rex indica esa función como un plan.
Rex muestra el estado de los programas en sus propias apps y envía notificaciones del sistema en la computadora.
Moshi envía las notificaciones push. Sin `moshi-hook` en un host, Moshi no puede ver las sesiones de Rex de ese host.

El host debe permanecer activo. Un host suspendido detiene sus agentes.

## P: ¿Cómo se conectan las partes?

1. Un agente se inicia en un pane de Rex. Rex define `REX_BLOCK` en ese pane.
2. El agente ejecuta sus hooks. El hook de Rex le da al agente su sesión y su pane. Los hooks de Moshi informan cada evento al daemon local `moshi-hook`.
3. El daemon envía el evento al servicio de Moshi. El servicio envía una notificación push al teléfono.
4. La persona responde en el teléfono. El daemon lee el pane, confirma que la solicitud no cambió y envía las teclas.
5. La vista de terminal y Chat View en Moshi usan una conexión SSH del teléfono al host.

Cada host tiene su propio servidor Rex y su propio emparejamiento de `moshi-hook`. Todos los emparejamientos apuntan a la misma cuenta de Moshi, así que un teléfono recibe los eventos de todos los hosts.

## P: ¿Cómo configuramos un host?

Haga este procedimiento en cada host. Los comandos son los mismos en cada host. Solo cambian la etiqueta del host y el token de emparejamiento.

1. Instale Rex. En macOS, instale Rex for Mac, que incluye el servidor. En Linux, use el instalador de la página de instalación de Rex y después ejecute `rex server install`.
2. Instale la skill y el hook de Rex para los agentes: `rex skill setup`. Agregue `--session-naming` solo si los agentes deben nombrar las sesiones.
3. Instale `moshi-hook` con el instalador de la página de instalación de Moshi. El instalador inicia el daemon como un servicio en segundo plano.
4. En la app Moshi, abra la guía de configuración y copie el token de emparejamiento.
5. Empareje el host: `moshi-hook pair --token <token> --name <label>`.
6. Instale los hooks de los agentes: `moshi-hook install`.
7. Reinicie el daemon: `moshi-hook service restart`.
8. Aplique la configuración de notificaciones de la sección siguiente.
9. Active el cifrado de extremo a extremo: `moshi-hook e2ee enable`. Después conecte el teléfono al host por SSH una vez.
10. Prepare el acceso SSH para el teléfono: `moshi-hook host setup`.
11. Reinicie cada agente que estaba en ejecución. Un agente lee sus hooks solo al iniciar.

Verifique el host:

```sh
rex server status
rex skill status
moshi-hook status
moshi-hook doctor
moshi-hook rex ls --json
```

`moshi-hook doctor` debe informar el daemon, el emparejamiento, el servidor Rex y los hooks de cada agente en uso.
`moshi-hook rex ls --json` debe mostrar `"running": true` y la lista de sesiones.

Mantenga el token de emparejamiento fuera de los repositorios, del chat y de los archivos de historial de shell que se sincronizan. El token es una credencial.
En macOS sin interfaz gráfica, el Keychain puede estar bloqueado. Desbloquéelo, o use `--store file` y proteja ese archivo.

## P: ¿Cómo conectamos los clientes?

Para los clientes Rex, seleccione un listener para cada servidor. SSH es el inicio recomendado, porque usa las llaves existentes:

```sh
rex hosts add <label> ssh://<user>@<host>
rex -S <label> ls
```

El listener integrado de Tailscale es la alternativa. Inicie el servidor con `--tailscale`, o ejecute `rex server tailscale on`.
Ejecute `rex server tailscale pair` para mostrar un código QR para Rex for iOS.
Un dispositivo de Tailscale con tag no tiene propietario, así que el servidor debe permitir a los miembros de la tailnet. Restrinja el acceso con grants de la tailnet.

Rex confía en quien llama solo por su conexión. No use un listener que acepte llamadas anónimas.
En Linux, active linger para la cuenta. Sin linger, el cierre de sesión detiene el servidor personal y sus sesiones.

Para la app Moshi, agregue cada host con el código QR o el enlace de `moshi-hook host setup`.
El teléfono necesita acceso de red al puerto SSH del host, por la red privada.

## P: ¿Qué configuración de notificaciones usamos?

Lea los valores actuales con `moshi-hook set`. Cambie uno con `moshi-hook set <name> <value>`.

| Ajuste | Uso | Razón |
| --- | --- | --- |
| `suppress-push-while-unlocked` | `off` | Con `on`, una Mac desbloqueada no envía push visible. Una persona que se aleja del escritorio sin bloquear la pantalla no recibe alerta. |
| `suppress-nested-agent-push` | `off` | Con `on`, un agente que otro agente inició no envía eventos ni solicitudes de aprobación. Los agentes delegados quedan en silencio. |
| `suppress-push-without-mux` | `on` | Un agente fuera de un multiplexor no tiene un pane que se pueda abrir desde el teléfono. |
| `mute-push` | `off` | Con `on`, los eventos de finalización y de error llegan sin banner. |

Seleccione `on` para los dos primeros ajustes solo cuando una persona siempre trabaja en el host.

En el teléfono, permita las notificaciones de Moshi en los ajustes del sistema. Active Live Activity en los ajustes de notificaciones de Moshi si el estado en la pantalla de bloqueo es necesario.

En Rex for Mac, los ajustes de actividad de programas controlan los indicadores de las tabs, las notificaciones del sistema, el contador del Dock y los sonidos en la computadora. Estos ajustes no cambian las notificaciones del teléfono.

## P: ¿Qué hooks instala cada herramienta?

Cada herramienta escribe sus propias entradas en los archivos de configuración de los agentes. Cada herramienta deja en su lugar las entradas de las otras herramientas.

| Herramienta | Agente | Ubicación | Eventos del hook |
| --- | --- | --- | --- |
| Rex | Claude Code | `~/.claude/settings.json` | `SessionStart` |
| Rex | Codex | `~/.codex/hooks.json` | `SessionStart` |
| Rex | OpenCode, Pi | Solo la skill | Ninguno |
| Moshi | Claude Code | `~/.claude/settings.json` | `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `PermissionRequest`, `Notification`, `Stop`, `SessionEnd` |
| Moshi | Codex | `~/.codex/hooks.json` | `SessionStart`, `UserPromptSubmit`, `PermissionRequest`, `Stop` |
| Moshi | OpenCode | `~/.config/opencode/plugins/moshi-hooks.ts` | Plugin |
| Moshi | Otros agentes | Vea la página de hooks de Moshi | Según el agente |
| Herdr | Claude Code | `~/.claude/hooks/herdr-agent-state.sh` | `SessionStart` |
| Herdr | Codex | `~/.codex/herdr-agent-state.sh` | `SessionStart` |
| Herdr | OpenCode | `~/.config/opencode/plugins/herdr-agent-state.js` | Plugin |

Qué hace cada hook. Las líneas de Rex y de Herdr vienen del código fuente del hook. Las líneas de Moshi vienen de los nombres de los eventos y de la documentación de Moshi:

- **`SessionStart` de Rex** ejecuta `rex __internal session-start --agent <agent>`. Le indica al agente que se ejecuta en Rex y le da el identificador del pane. Para Claude Code, también informa la conversación a Rex, para que Rex pueda reanudarla después de un reinicio del servidor. Con el nombrado de sesiones activo, le indica al agente que nombre la sesión.
- **`SessionStart` y `SessionEnd` de Moshi** abren y cierran el registro del agente en Moshi. `SessionEnd` termina la Live Activity.
- **`UserPromptSubmit` de Moshi** marca el agente como en trabajo.
- **`Stop` de Moshi** marca el turno como completo y envía el evento de finalización.
- **`PermissionRequest` y `Notification` de Moshi** envían una solicitud de aprobación. El matcher de `Notification` es `permission_prompt`.
- **`PreToolUse` y `PostToolUse` de Moshi** tienen los matchers `AskUserQuestion` y `ExitPlanMode`. Envían una pregunta o un plan al teléfono y lo retiran después de la respuesta.
- **`SessionStart` de Herdr** informa la sesión del agente al socket del servidor Herdr, para que Herdr pueda identificar y reanudar el agente. Termina de inmediato cuando `HERDR_ENV` no es `1`. Fuera de un pane de Herdr, no hace nada.

Moshi también agrega un directorio de plugins de Claude Code con `CLAUDE_CODE_PLUGIN_DIRS`. Ese plugin envía la sugerencia del siguiente prompt a Chat View.
Moshi agrega la skill `moshi-visuals` cuando las visualizaciones en línea están activas.

Otras herramientas pueden agregar hooks a los mismos archivos, por ejemplo una herramienta de historial de shell. No elimine una entrada que no puede identificar.

Liste los hooks instalados de Claude Code:

```sh
jq -r '.hooks | to_entries[] | .key as $e | .value[] | (.matcher // "") as $m | .hooks[] | [$e, $m, .command] | @tsv' ~/.claude/settings.json
```

Pida a cada herramienta su propia vista:

```sh
rex skill status
moshi-hook doctor
herdr integration status
```

## P: ¿Qué reemplaza cada función de Herdr?

| Función de Herdr | Reemplazo en este perfil | Límite |
| --- | --- | --- |
| Informe de la sesión del agente con el hook de Herdr | Hook `SessionStart` de Rex | Rex reanuda Claude Code y Pi. Los otros agentes se reinician como un shell en el mismo directorio. |
| Estado del agente en la barra lateral de Herdr | Estado de programas en las tabs de Rex y estado del agente en la barra lateral de Moshi | Rex muestra solo el estado que un programa informa. |
| Aprobaciones en el teléfono | Bandeja de entrada de Moshi con `moshi-hook` | Sin diferencia. |
| Selector de sesiones en el teléfono | Selector de sesiones de Moshi con `moshi-hook` | Rex no tiene panel de atajos, gestos de deslizamiento ni enlaces profundos de sesión en Moshi. |
| `herdr pane read` y `herdr pane wait-output` | `rex capture` y `rex wait` | Ninguno. |
| Comandos de worktree | Herdr, o `git worktree` | Rex no administra worktrees. |

No ejecute agentes en los dos multiplexores en un mismo host. Dos listas de sesiones ocultan trabajo.

## P: ¿Cómo eliminamos las integraciones de agentes de Herdr?

Elimínelas cuando ningún agente del host se ejecuta en un pane de Herdr. Conserve el programa Herdr si el equipo lo usa para worktrees.

1. Registre el estado actual: `herdr integration status`.
2. Haga una copia con fecha de cada archivo de configuración de agente que la salida de estado nombra.
3. Elimine cada integración que muestra `current` u `outdated`: `herdr integration uninstall <agent>`.
4. Verifique que Herdr muestra `not installed` para cada agente.
5. Verifique que los otros hooks permanecen en su lugar: `rex skill status` y `moshi-hook doctor`.
6. Reinicie cada agente.

Para restaurar una integración, ejecute `herdr integration install <agent>`.

## P: ¿Cómo agregamos nuestros propios hooks y notificaciones?

No edite un archivo de hook que una herramienta administra. Una reinstalación lo reemplaza. Ponga un hook nuevo en un archivo separado y en una entrada de configuración separada.
Nombre un hook por su función, no por el multiplexor. Mantenga cada hook rápido, y haga que termine con `0` cuando su herramienta no está presente.

Para scripts y trabajos largos, use los comandos de `moshi-hook`. No necesitan un agente:

```sh
mise run verify && moshi-hook notify "verify passed" || moshi-hook notify --error "verify failed"
moshi-hook ask "Start the release?" && mise run release
id=$(moshi-hook job start --source backup "Backup")
moshi-hook job update "$id" --progress 50 --message "half complete"
moshi-hook job end "$id"
```

`notify` y `job` son de mejor esfuerzo y terminan con `0` cuando Moshi no está disponible. Use `notify --strict` cuando la entrega es evidencia.
`ask` espera hasta que llega la respuesta. Termina con `0` para aprobación, `1` para rechazo, `3` para tiempo agotado y `4` cuando Moshi no está disponible.
Cuando Moshi no está disponible y la entrada es una terminal, `ask` pregunta en la terminal. Use `--require-remote` para evitarlo.

Un programa puede informar su propio estado a Rex con el Program Status Protocol. Los estados son `idle`, `working`, `done`, `blocked` y `error`:

```sh
printf '\e]7501;state=working:app=backup\e\\'
```

Un script Lua de Rex puede reaccionar a `terminal.program_status_changed` y a otros eventos. Use eso para la automatización en Rex, no para las notificaciones del teléfono.

## P: ¿Cuáles son las reglas de privacidad y seguridad?

- Los eventos de los agentes salen de la red privada. Van al servicio de Moshi y al servicio push del fabricante del teléfono.
- Una solicitud de aprobación puede contener un comando completo, una ruta o un prompt. Active el cifrado de extremo a extremo en cada host.
- Con el cifrado de extremo a extremo, un teléfono obtiene la llave solo por su propia conexión SSH al host.
- Los datos de la terminal, Chat View y los diffs van directamente entre el teléfono y el host.
- Una aprobación desde el teléfono tiene el mismo efecto que una aprobación en el teclado. Lea la solicitud completa antes de aprobarla.
- No apruebe una acción destructiva o con efecto externo desde un banner de la pantalla de bloqueo. Abra primero el pane.
- Mantenga el servidor Rex en sockets locales, SSH o la red privada. No publique un listener.
- Revoque el acceso de un teléfono perdido: `moshi-hook host list`, `moshi-hook host revoke` y la lista de dispositivos de la red privada.
- Retire un host del servicio con `moshi-hook unpair`, `moshi-hook uninstall` y `rex skill remove`.

## P: ¿Cómo aceptamos la configuración de un host?

| Verificación | Resultado esperado |
| --- | --- |
| `moshi-hook doctor` | Ninguna verificación fallida para los agentes en uso |
| `moshi-hook notify "test"` | Una notificación push llega al teléfono |
| Un agente en un pane de Rex solicita un permiso | Llega una solicitud de aprobación, y la respuesta del teléfono llega al pane |
| La misma solicitud se responde en el teclado | La solicitud se cierra en el teléfono |
| Un agente termina un turno mientras el host está desbloqueado | Llega una notificación de finalización |
| Un agente delegado solicita un permiso | Llega una solicitud de aprobación |
| El servidor Rex se reinicia | Las sesiones y las tabs regresan, y Claude Code reanuda su conversación |
| El teléfono se desconecta y se conecta de nuevo | La sesión y el trabajo continúan |
| Un agente se inicia fuera de Rex | No llega ninguna notificación push |

Registre las versiones de las herramientas, la fecha y cada verificación fallida en el elemento de trabajo.

## Referencias

- [Rex documentation](https://www.superlogical.com/rex/docs)
- [Rex agent setup](https://www.superlogical.com/rex/docs/automate/agent-skill)
- [Rex Program Status Protocol](https://www.superlogical.com/rex/docs/build/program-status)
- [Rex session restore](https://www.superlogical.com/rex/docs/features/session-restore)
- [Rex remote access](https://www.superlogical.com/rex/docs/linux/remote-access)
- [Rex Lua events](https://www.superlogical.com/rex/docs/automate/lua-events)
- [Rex privacy and telemetry](https://www.superlogical.com/rex/docs/reference/privacy)
- [Moshi and Rex](https://getmoshi.app/docs/rex)
- [Moshi multiplexer support](https://getmoshi.app/docs/multiplexer)
- [Moshi hooks](https://getmoshi.app/docs/hooks)
- [Moshi hook installation](https://getmoshi.app/docs/install-moshi-hook)
- [Moshi hook settings](https://getmoshi.app/docs/hook-settings)
- [Moshi notifications](https://getmoshi.app/docs/notifications)
- [Moshi end-to-end encryption](https://getmoshi.app/docs/e2ee)
- [Herdr](https://herdr.dev/)
