# DesafioPOO
# 📱 Sistema de Modelagem de Smartphones em C#

## 📋 Descrição do Projeto
Este projeto é uma implementação em C# que demonstra os conceitos fundamentais da Programação Orientada a Objetos (POO) através da modelagem de um sistema de smartphones. O sistema foi desenvolvido como parte de um desafio técnico para criar uma abstração de celulares com diferentes marcas e comportamentos.

## 🎯 Objetivos
- Demonstrar os princípios da POO: **Abstração, Encapsulamento, Herança e Polimorfismo**
- Criar um sistema reutilizável e extensível para diferentes marcas de smartphones
- Implementar classes abstratas e concretas seguindo um diagrama UML
- Praticar boas práticas de desenvolvimento em C#

## 🏗️ Arquitetura do Projeto

### Diagrama de Classes
```
            +----------------------------------+
            |      <<abstract>> Smartphone     |
            +----------------------------------+
            | - Modelo: string                 |
            | - IMEI: string                   |
            | - Memoria: int                   |
            | + Numero: string                 |
            +----------------------------------+
            | + Ligar()                        |
            | + ReceberLigacao()               |
            | + InstalarAplicativo(string): void |
            +----------------------------------+
                        /_\
                         |
            +------------------------+
            |                        |
    +---------------+        +---------------+
    |     Nokia     |        |    Iphone     |
    +---------------+        +---------------+
    | + InstalarAplicativo()| + InstalarAplicativo()|
    +---------------+        +---------------+
```

## 🧱 Estrutura do Código

### 1. **Classe Abstrata `Smartphone`**
```csharp
public abstract class Smartphone
{
    // Propriedades encapsuladas
    public string Numero { get; set; }
    private string Modelo { get; set; }
    private string IMEI { get; set; }
    private int Memoria { get; set; }
    
    // Métodos concretos
    public void Ligar() { Console.WriteLine("Ligando..."); }
    public void ReceberLigacao() { Console.WriteLine("Recebendo ligação..."); }
    
    // Método abstrato (deve ser implementado pelas classes filhas)
    public abstract void InstalarAplicativo(string nomeApp);
}
```

### 2. **Classe `Nokia`**
```csharp
public class Nokia : Smartphone
{
    public Nokia(string numero, string modelo, string imei, int memoria) 
        : base(numero, modelo, imei, memoria) { }
    
    public override void InstalarAplicativo(string nomeApp)
    {
        Console.WriteLine($"Instalando o aplicativo '{nomeApp}' no Nokia...");
    }
}
```

### 3. **Classe `Iphone`**
```csharp
public class Iphone : Smartphone
{
    public Iphone(string numero, string modelo, string imei, int memoria) 
        : base(numero, modelo, imei, memoria) { }
    
    public override void InstalarAplicativo(string nomeApp)
    {
        Console.WriteLine($"Instalando o aplicativo '{nomeApp}' no iPhone...");
    }
}
```

## 🚀 Como Executar o Projeto

### Pré-requisitos
- [.NET 6.0 SDK](https://dotnet.microsoft.com/download) ou superior
- IDE de sua preferência (VS Code, Visual Studio, Rider)
- Git (opcional, para controle de versão)

### Passos para Execução
1. Clone o repositório:
```bash
git clone https://github.com/seu-usuario/sistema-smartphones.git
cd sistema-smartphones
```

2. Restaure as dependências:
```bash
dotnet restore
```

3. Execute o projeto:
```bash
dotnet run
```

4. Saída esperada:
```
Smartphone Nokia:
Ligando...
Recebendo ligação...
Instalando o aplicativo 'WhatsApp' no Nokia...

Smartphone iPhone:
Ligando...
Recebendo ligação...
Instalando o aplicativo 'Instagram' no iPhone...
```

## 📁 Estrutura de Arquivos
```
DesafioPOO/
├── Models/
│   ├── Smartphone.cs    # Classe abstrata base
│   ├── Nokia.cs         # Implementação Nokia
│   └── Iphone.cs        # Implementação iPhone
├── Program.cs           # Classe principal com testes
├── DesafioPOO.csproj    # Arquivo de projeto
└── README.md            # Documentação
```

## 🎭 Conceitos de POO Demonstrados

### ✅ **Abstração**
- `Smartphone` é uma classe abstrata que define o modelo geral
- Captura características essenciais ignorando detalhes irrelevantes

### ✅ **Encapsulamento**
- Propriedades `Modelo`, `IMEI` e `Memoria` são privadas
- Acesso controlado através de métodos públicos

### ✅ **Herança**
- `Nokia` e `Iphone` herdam características de `Smartphone`
- Reutilização de código e criação de hierarquia

### ✅ **Polimorfismo**
- Método `InstalarAplicativo` é sobrescrito em cada classe concreta
- Mesma interface, comportamentos diferentes

## 🔧 Extensibilidade do Sistema

O sistema foi projetado para ser facilmente estendido:

### Adicionar nova marca:
```csharp
public class Samsung : Smartphone
{
    public Samsung(string numero, string modelo, string imei, int memoria) 
        : base(numero, modelo, imei, memoria) { }
    
    public override void InstalarAplicativo(string nomeApp)
    {
        Console.WriteLine($"Instalando o aplicativo '{nomeApp}' no Samsung Galaxy Store...");
    }
}
```

### Adicionar novos comportamentos:
```csharp
public abstract class Smartphone
{
    // Método virtual para permitir extensão
    public virtual void TirarFoto()
    {
        Console.WriteLine("Tirando foto...");
    }
}
```

## 🧪 Testes Implementados

O `Program.cs` inclui testes que demonstram:
1. Criação de objetos `Nokia` e `Iphone`
2. Chamada de métodos herdados (`Ligar`, `ReceberLigacao`)
3. Polimorfismo através de `InstalarAplicativo`
4. Validação da herança e encapsulamento

## 📚 Aprendizados

Este projeto reforça:
- Diferença entre classes abstratas e concretas
- Quando usar `abstract` vs `virtual` vs `override`
- Boas práticas de design orientado a objetos
- Construção de hierarquias de classes eficientes

## 🤝 Contribuindo

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/nova-marca`)
3. Commit suas mudanças (`git commit -m 'Adiciona marca Xiaomi'`)
4. Push para a branch (`git push origin feature/nova-marca`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 👥 Autor

- **Thayná Batista da Silva** - [GitHub Profile]([https://github.com/seu-usuario](https://github.com/thaynabds))
- Desenvolvido como parte do desafio .NET da DIO

## 🔗 Links Úteis
- [Documentação do .NET](https://docs.microsoft.com/dotnet/)
- [C# Programming Guide](https://docs.microsoft.com/dotnet/csharp/programming-guide/)
- [Principles of OOP](https://docs.microsoft.com/dotnet/csharp/fundamentals/object-oriented/)

---
⭐ **Se este projeto foi útil, deixe uma estrela no repositório!**
