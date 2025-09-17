using System;

class Program
{
    static void Main()
    {
        // Entrada de dados
        Console.Write("Digite a temperatura em graus Celsius: ");
        double celsius = Convert.ToDouble(Console.ReadLine());

        // Processamento: fórmula de conversão
        double fahrenheit = (celsius * 9 / 5) + 32;

        // Saída
        Console.WriteLine("\nA temperatura em Fahrenheit é: " + fahrenheit + "°F");
    }
}

