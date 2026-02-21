# addition-of-diagonal-elements
//for addition of diagonal elements //
#include <stdio.h>

int main()
{
    int a[10][10], i, j, m, n, sum = 0;

    printf("Enter number of rows and columns: ");
    scanf("%d %d", &m, &n);

    if(m == n)   // Diagonal possible only for square matrix
    {
        printf("Enter matrix elements:\n");

        for(i = 0; i < m; i++)
        {
            for(j = 0; j < n; j++)
            {
                scanf("%d", &a[i][j]);
            }
        }

        for(i = 0; i < m; i++)
        {
            sum = sum + a[i][i];   // Main diagonal
        }

        printf("Sum of diagonal elements = %d", sum);
    }
    else
    {
        printf("Diagonal not possible (Not a square matrix)");
    }

    return 0;
}