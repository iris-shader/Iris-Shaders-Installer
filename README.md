# Iris Shaders Installer (`1.12.5`) — Java 21 Shader & Sodium Setup

**Iris-Shaders-Installer** (`1.12.5`) pairs **Iris Shaders** with **Sodium** across **Fabric** and **NeoForge** profiles using a clean **Java 21** manifest builder — preserving vanilla worlds while configuring GLSL shader packs such as Complementary Reimagined, Bliss, and BSL.

<img width="256" height="256" alt="images1" src="https://github.com/user-attachments/assets/d7562f28-af2d-4a59-bd42-414aca9d1177" />
<img width="464" height="592" alt="images2" src="https://github.com/user-attachments/assets/48383794-1b2e-46b1-b4d6-971cdf553147" /><img width="462" height="590" alt="images3" src="https://github.com/user-attachments/assets/ae64cfab-ae08-479a-b78d-e7698b9bd3cf" />

<img width="596" height="335" alt="images4" src="https://github.com/user-attachments/assets/df96191c-7f07-4362-8d48-36a403f857cc" />

## Fabric & NeoForge Shader Pipeline

- **Sodium Parity**: Aligns Iris `1.12.5` with matching Sodium chunk-renderer revisions to avoid mixin mismatches on Minecraft 1.21+ / 26.x.
- **Hot-Swap Shader Packs**: Validates `shaderpacks/` directory layouts and emits clean `iris.properties` defaults with configurable shadow-map resolutions.
- **Clean Profile Isolation**: Writes standalone launcher profile JSON without touching existing vanilla or modded game directories.
<img width="350" height="197" alt="images5" src="https://github.com/user-attachments/assets/824a655a-7f7e-47ed-a57f-cd4390109f95" />
<img width="1280" height="720" alt="images6" src="https://github.com/user-attachments/assets/8486153f-49a1-485a-a947-261f1fbe40f0" />

## Java 21 Profile Builder Usage

```bash
javac -d out src/main/java/dev/iris/ShaderSetupCli.java
java -cp out dev.iris.ShaderSetupCli --loader fabric --pack Complementary --shadows 2048
```
<img width="639" height="312" alt="images7" src="https://github.com/user-attachments/assets/63bbf5eb-5aca-41aa-971b-4bb0b94e736d" />
