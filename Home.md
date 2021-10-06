
# Tabela decisões/condições 

| D | Condição| Situação para True | Situação para False|
| :--: | :----: | :----:| :-----: |
| 277 | (pos + 1) < c.length | (pos + 1) < c.length | (pos + 1) >= c.length |
| 278 | c[pos] == 'o' | c[pos] == 'o' | c[pos] != 'o' |
| 278 | c[pos + 1] == 'e' | c[pos + 1] == 'e' | c[pos + 1] != 'e' |
| 281 | c[pos] == 'O' | c[pos] == 'O' | c[pos] != 'O' |
| 281 | c[pos + 1] == 'E' | c[pos + 1] == 'E' | c[pos + 1] != 'E' |
| 284 | c[pos] == 'a' | c[pos] == 'a' | c[pos] != 'a' |
| 284 | c[pos + 1] == 'e' | c[pos + 1] == 'e' | c[pos + 1] != 'e' |
| 287 | (c[pos] == 'A'| (c[pos] == 'A' | (c[pos] != 'A'|
| 287 | c[pos + 1] == 'E' | c[pos + 1] == 'E' | c[pos + 1] != 'E' |
| 290 | c[pos] == 's' | c[pos] == 's' | c[pos] != 's' |
| 290 | c[pos + 1] == 's' | c[pos + 1] == 's' | c[pos + 1] != 's' |
| 293 | c[pos] == 'A' | c[pos] == 'A' | c[pos] != 'A' |
| 293 | c[pos + 1] == 'A' | c[pos + 1] == 'A' | c[pos + 1] != 'A' |
| 296 |  c[pos] == 'a' | c[pos] == 'a' | c[pos] != 'a' ||
| 296 | c[pos + 1] == 'a' | c[pos + 1] == 'a' | c[pos + 1] != 'a' |
| 300 | "ijoOlL".indexOf(c[pos]) >= 0 | "ijoOlL".indexOf(c[pos]) >= 0 | "ijoOlL".indexOf(c[pos]) < 0 |

# Tabela de casos de testes elaborados

| Caso de Teste | Entrada | Saída Esperada|
| :--: | :----: | :----:| 
| 1 | char[] = {'a' , 'b'} <br> pos = 1| Optional.empty()
| 2 | char[] = {'a' , 'b', 'o', 'e'} <br> pos = 2 | Optional.of("oe")
| 3  | char[] = {'O' , 'E'} <br> pos = 0 | Optional.of("OE")
| 4  | char[] = {'a' , 'e'} <br> pos = 0 | Optional.of("ae")
| 5  | char[] = {'A' , 'E'} <br> pos = 0 | Optional.of("AE")
| 6  | char[] = {'s' , 's'} <br> pos = 0 | Optional.of("ss")
| 7  | char[] = {'A' , 'A'} <br> pos = 0 | Optional.of("AA")
| 8  | char[] = {'a' , 'a'} <br> pos = 0 | Optional.of("aa")
| 9  | char[] = {'o' , 'g'} <br> pos = 0 | Optional.of("o")
| 10  | char[] = {'O' , 'g'} <br> pos = 0 | Optional.of("O")
| 11  | char[] = {'a' , 'g'} <br> pos = 0 | Optional.empty()
| 12  | char[] = {'A' , 'g'} <br> pos = 0 | Optional.empty()
| 13  | char[] = {'s' , 'g'} <br> pos = 0 | Optional.empty()
| 14  | char[] = {'h' , 'e'} <br> pos = 0 | Optional.empty()
| 15  | char[] = {'h' , 'E'} <br> pos = 0 | Optional.empty()
| 16  | char[] = {'h' , 's'} <br> pos = 0 | Optional.empty()
| 17  | char[] = {'h' , 'a'} <br> pos = 0 | Optional.empty()
| 18  | char[] = {'h' , 'A'} <br> pos = 0 | Optional.empty()