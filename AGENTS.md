<!-- Копия. Источник: agent-rules/profiles/nergan/tree/minecraft/mods/ports/cull-less-leaves-for-neoforge/AGENTS.md. Правь источник, затем запусти `ws sync`. -->
# Cull Less Leaves — инструкции для AI-агентов

NeoForge-порт Cull Less Leaves на Minecraft 1.21.1. Fabric-версия — оригинальный мод isXander, вторую сборку здесь не делать. `mod_id` — `culllessleaves`.

## Опыт

Новые уроки — `agent-rules/profiles/nergan/lessons/inbox/`; постоянные AGENTS свободно не переписывай.

## Скиллы

Сборка/загрузчик: `agent-rules/profiles/nergan/skills/mc-mod-build/SKILL.md`. Перед багфиксом — ponytail. Версии — из `gradle.properties` этого мода.

## Правила

- Общие правила (поиск, Kotlin, jar, issues, git): `minecraft/mods/AGENTS.md` и `agent-rules/profiles/nergan/skills/mc-mod-build/SKILL.md`.

CDN: только через `modpacks`; см. `agent-rules/profiles/nergan/skills/mc-modpack-cdn/SKILL.md`.

## Готово

См. `agent-rules/profiles/nergan/skills/mc-mod-build/SKILL.md`.

## Локальные инструменты

Kidou/CDN: `agent-rules/profiles/nergan/skills/mc-modpack-cdn/SKILL.md` и `minecraft/modpacks/AGENTS.md`.

## Проверка мода и сборки

Работа над модом или сборкой заканчивается только после тестов, проверки запуском локального сервера и локального клиента. Сборка jar без этого не считается готовой.

## Modrinth

На Modrinth у каждой пары версии Minecraft и загрузчика одна версия: самая новая. Релиз снимает прежние версии этого слота и ставит на их место текущий jar.

## Craft Anything

См. `agent-rules/profiles/nergan/skills/craft-anything/SKILL.md`.

NeoForge-порт уже отделён от Fabric-мода isXander. Вторую сборку здесь не делать и оригинал заново не вскрывать. Поиск форка идёт раньше. Deep выключен. `mod_id` остаётся `culllessleaves`.
