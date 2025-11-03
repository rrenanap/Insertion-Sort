# Insertion-Sort

public class InsertionSortExample {

    public static void insertionSort(int[] array) {
        int n = array.length;

        for (int i = 1; i < n; i++) {
            int chave = array[i]; // Elemento atual a ser inserido
            int j = i - 1;

            while (j >= 0 && array[j] > chave) {
                array[j + 1] = array[j];
                j--;
            }

            array[j + 1] = chave;
        }
    }

    public static void main(String[] args) {
        int[] numeros = {9, 3, 5, 1, 4, 8, 2};

        System.out.println("Antes da ordenação:");
        for (int num : numeros) {
            System.out.print(num + " ");
        }

        insertionSort(numeros);

        System.out.println("\n\nDepois da ordenação:");
        for (int num : numeros) {
            System.out.print(num + " ");
        }
    }
}
