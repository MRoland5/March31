int primE(int szam) {
    if (szam < 2)
        return 0;
    for (int i = 2; i * i <= szam; i++) {
        if (szam % i == 0)
            return 0;
    }
    return 1; 
}
int primSzamDb(int tomb[], int n) {
    int db = 0;
    for (int i = 0; i < n; i++) {
        if (primE(tomb[i])) {
            db++;
        }
    }
    return db;
