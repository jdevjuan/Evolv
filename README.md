# Evolv

Aplicativo mobile voltado ao desenvolvimento pessoal, desenvolvido com Flutter e Dart, com foco em simplicidade, autonomia e privacidade dos dados do usuário.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

## Sobre o projeto

O Evolv é um aplicativo de desenvolvimento pessoal criado para auxiliar o usuário em sua evolução individual.

O projeto utiliza armazenamento local com SQLite, permitindo que os dados permaneçam no próprio dispositivo, sem depender de servidores externos para sua persistência.

## Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Flutter | Desenvolvimento da aplicação mobile |
| Dart | Linguagem de programação |
| SQLite | Persistência de dados local |
| Android | Plataforma de distribuição |
| Git e GitHub | Versionamento de código |

## Características

- Aplicação mobile desenvolvida com Flutter.
- Persistência de dados utilizando SQLite.
- Armazenamento diretamente no dispositivo.
- Independência de servidores externos para armazenamento.
- Versão APK para instalação em dispositivos Android.

## Executando o projeto

### Pré-requisitos

- Flutter SDK
- Dart SDK
- Android SDK
- Emulador Android ou dispositivo físico
- Git

### Instalação

Clone o repositório:

```bash
git clone https://github.com/jdevjuan/Evolv.git
```

Acesse o diretório:

```bash
cd Evolv
```

Instale as dependências:

```bash
flutter pub get
```

Execute a aplicação:

```bash
flutter run
```

## Gerando o APK

Para gerar uma versão instalável para Android:

```bash
flutter build apk --release
```

O arquivo APK será gerado em:

```text
build/app/outputs/flutter-apk/app-release.apk
```

## Armazenamento de dados

O Evolv utiliza SQLite como solução de persistência local.

Essa abordagem permite armazenar informações diretamente no dispositivo do usuário, sem a necessidade de manter uma infraestrutura de banco de dados remota.

## Objetivos do projeto

- Aplicar conhecimentos em desenvolvimento mobile.
- Explorar o ecossistema Flutter e Dart.
- Trabalhar com persistência de dados local.
- Desenvolver uma aplicação voltada ao desenvolvimento pessoal.
- Gerar uma versão instalável para dispositivos Android.

## Autor

**Juan Feliciano**

Desenvolvedor Full Stack e estudante de Análise e Desenvolvimento de Sistemas.

[GitHub](https://github.com/jdevjuan) |
[LinkedIn](https://www.linkedin.com/in/juan-feliciano-0742a2421/)
