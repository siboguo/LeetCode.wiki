 for(int l = 0; l < col; l++)
			{
                for(int j = 0; j < row; j++)
				{
                    int i = l + j;
                    if(i<col)
                        Console.Write(a[j][i]);
				}
			}