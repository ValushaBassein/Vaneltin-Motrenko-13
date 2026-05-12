# Vaneltin-Motrenko-13
Экзамен по системному программированию вариант 13

Студент  Мотренко Валентин 
Вариант 13  
Задание 
13. Обратный массив Создать массив из 5 чисел, введенных пользователем. Вывести массив в обратном порядке (не меняя исходный, просто циклом).

Код решения
int[] numbers = new int[5];

for (int i = 0; i < numbers.Length; i++)
{
    Console.Write($"Введите число {i + 1}: ");
    numbers[i] = Convert.ToInt32(Console.ReadLine());
}

Console.WriteLine("\nИсходный массив: " + string.Join(", ", numbers));

Console.Write("Массив в обратном порядке: ");
for (int i = numbers.Length - 1; i >= 0; i--)
{
    Console.Write(numbers[i]);
    if (i > 0) Console.Write(", ");
}
Console.WriteLine();
