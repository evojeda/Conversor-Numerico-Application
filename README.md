# Conversor Numérico (SOAP Client)

Este projeto é uma aplicação Java simples que demonstra como consumir um **Web Service SOAP** externo para converter valores numéricos em sua representação por extenso em inglês.

## 🚀 Como funciona

A aplicação utiliza a biblioteca `jakarta.xml.ws` para se conectar ao WSDL do serviço *DataAccess*, cria um proxy do serviço e invoca o método `numberToWords`.

**Exemplo:**

* **Entrada:** `2004`
* **Saída:** `two thousand and four`

## 🛠️ Tecnologias Utilizadas

* **Java 17+** (ou versão compatível com Jakarta EE)
* **JAX-WS (Jakarta XML Web Services)**: Para o consumo do serviço SOAP.
* **WSDL Externo**: [NumberConversion Service](https://www.dataaccess.com/webservicesserver/NumberConversion.wso?WSDL)

## 📋 Estrutura Principal

O código está concentrado na classe `ConversorNumericoApplication`, que realiza os seguintes passos:
1. Define a URL do **WSDL** e o **Target Namespace**.
2. Instancia o serviço via `QName`.
3. Obtém a porta do serviço através da interface `NumberConversionSoapType`.
4. Converte um `BigInteger` para `String` e exibe o resultado no console.
