# Robertron Motion Control · celular (somente acompanhamento)

O app abre `/painel/acompanhar`, servida pelo próprio servidor do robô. Não comanda nada,
não renova sessão e não tem botão de parada: os comandos e a parada ficam no PC e no corte físico.

## Android (APK de teste)
```
node gerar_apk.mjs 192.168.3.10:3000
```
- O endereço entra no APK: o Android só libera HTTP sem criptografia para ele (`network_security_config.xml`).
  Se o IP do PC mudar, gere outro APK com o novo endereço.
- Usa o JDK 21 e o Android SDK portáteis de `C:\Robertron\ferramentas` (ou `JAVA_HOME`/`ANDROID_HOME`).
- A assinatura é **só de teste** (`assinatura-teste/`, fora do Git). Para distribuir, crie uma chave própria.
- Saída: `dist/Robertron-Acompanhamento-<ip>.apk`. Instale com "fontes desconhecidas" liberado no celular.

## iPhone (etapa posterior)
Exige um Mac com Xcode e uma conta Apple. O projeto já está pronto para isso:
```
npm install --save-exact @capacitor/ios@7.0.1
npx cap add ios
```
No `Info.plist`, libere HTTP só para o IP do servidor (`NSAppTransportSecurity` →
`NSExceptionDomains` → o IP, com `NSExceptionAllowsInsecureHTTPLoads`), nunca para tudo.

## Testes
```
node --test testes/acompanhamento.test.mjs
```
