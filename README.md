# CityFix

Um buraco na estrada, uma fotografia e um ticket que alguém tem de fechar.

O CityFix é uma aplicação Android onde os munícipes registam ocorrências urbanas com localização, fotos e vídeo, e onde a câmara as acompanha até à resolução. Fi-la com o Rafael Marques em Arquiteturas Móveis (ISEC, 2026/27). **Nota final: 20/20.**

## O que faz

A mesma app serve três perfis:

- **Anónimo:** entra só a menos de 10 km do centro de Coimbra e vê ocorrências públicas, sem dados pessoais e com localização aproximada.
- **Munícipe:** regista-se, espera pela validação de um operador e depois pode reportar, conversar com a câmara e reabrir uma ocorrência até 5 dias após a resolução.
- **Operador municipal:** valida munícipes, gere categorias e leva cada ocorrência até ao fecho, com prova fotográfica obrigatória.

## A minha parte

Tratei sobretudo do percurso de uma ocorrência, do formulário ao fecho:

- criação de ocorrências com fotos e vídeo, listas, detalhe e chat em tempo real;
- junção automática de duplicados a menos de 10 metros;
- cache local e fila de envio, para reportar sem rede;
- deteção de impactos na estrada com o acelerómetro e alertas de proximidade;
- notificações em segundo plano.

O registo, a autenticação, os perfis e as restantes áreas foram divididos com o Rafael.

## Decisões de que gosto

- **A app não é a única a impor regras.** O acesso aos dados passa por Row Level Security, RPCs e triggers no Supabase.
- **O envio aguenta falhas.** As ocorrências ficam numa fila persistente e o WorkManager envia-as quando houver rede.
- **Entrada aos 20 metros, saída aos 25.** Essa folga evita que o alerta de proximidade ligue e desligue na fronteira.

## Limites conhecidos

- Sem rede não é possível enviar mensagens, responder a pedidos de informação nem reabrir ocorrências.
- As notificações não usam Firebase Cloud Messaging: se o Android terminar o processo, deixam de chegar.

## Tecnologias

Kotlin, Jetpack Compose, Material 3, MVVM com StateFlow, Supabase (Auth, PostgreSQL com RLS, Storage, Realtime), WorkManager, osmdroid, Coil e Media3.

## Como executar

```bash
git clone https://github.com/DiogoFSP/CityFix-AMOV.git
```

Abre a pasta `CityFix/` no Android Studio, sincroniza o Gradle e corre a configuração `app` (Android 7.0 ou superior). Para usar o teu próprio projeto Supabase, cria `CityFix/local.properties`:

```properties
SUPABASE_URL=https://<id-do-projeto>.supabase.co
SUPABASE_ANON_KEY=<chave-publica>
```

Testes unitários, dentro de `CityFix/`:

```bash
./gradlew testDebugUnitTest
```

## Autores

[Diogo Pinto](https://diogodev.pt) e [Rafael Marques](https://github.com/Rafael-Marques-960). Este repositório é um fork do [original](https://github.com/Rafael-Marques-960/CityFix-AMOV), com o histórico de commits dos dois.
