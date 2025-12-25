#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define MAX_DECK 60
#define MAX_HAND 20
#define MAX_NAME 30

// ================= STRUCT =================
typedef struct {
    char name[MAX_NAME];
    int hp;
    int atk;
    int cost;
    int level;
    int exp;
} Pokemon;

typedef struct {
    char type[10]; // pokemon / energy
    Pokemon pokemon;
} Card;

typedef struct {
    Card deck[MAX_DECK];
    int deckSize;
    Card hand[MAX_HAND];
    int handSize;
    Pokemon active;
    int hasActive;
    int energy;
} Player;

// ================= DATA POKEMON =================
Pokemon pokemonPool[] = {
    {"Pikachu", 60, 20, 1, 1, 0},
    {"Charmander", 70, 25, 1, 1, 0},
    {"Squirtle", 80, 18, 1, 1, 0},
    {"Bulbasaur", 75, 22, 1, 1, 0},
    {"Eevee", 65, 21, 1, 1, 0}
};

// ================= FUNGSI =================
void shuffleDeck(Card deck[], int size) {
    for (int i = 0; i < size; i++) {
        int r = rand() % size;
        Card temp = deck[i];
        deck[i] = deck[r];
        deck[r] = temp;
    }
}

void initDeck(Player *p) {
    p->deckSize = 0;
    p->handSize = 0;
    p->energy = 0;
    p->hasActive = 0;

    // 40 Pokemon
    for (int i = 0; i < 40; i++) {
        p->deck[p->deckSize].pokemon = pokemonPool[i % 5];
        strcpy(p->deck[p->deckSize].type, "pokemon");
        p->deckSize++;
    }

    // 20 Energy
    for (int i = 0; i < 20; i++) {
        strcpy(p->deck[p->deckSize].type, "energy");
        p->deckSize++;
    }

    shuffleDeck(p->deck, p->deckSize);
}

void drawCard(Player *p) {
    if (p->deckSize == 0) {
        printf("Deck habis!\n");
        return;
    }
    p->hand[p->handSize++] = p->deck[--p->deckSize];
}

void showHand(Player *p) {
    for (int i = 0; i < p->handSize; i++) {
        if (strcmp(p->hand[i].type, "pokemon") == 0)
            printf("%d. Pokemon: %s\n", i+1, p->hand[i].pokemon.name);
        else
            printf("%d. Energy Card\n", i+1);
    }
}

void playPokemon(Player *p, int idx) {
    if (strcmp(p->hand[idx].type, "pokemon") != 0) {
        printf("Bukan kartu Pokemon!\n");
        return;
    }
    p->active = p->hand[idx].pokemon;
    p->hasActive = 1;

    for (int i = idx; i < p->handSize - 1; i++)
        p->hand[i] = p->hand[i+1];
    p->handSize--;
}

void attachEnergy(Player *p) {
    for (int i = 0; i < p->handSize; i++) {
        if (strcmp(p->hand[i].type, "energy") == 0) {
            p->energy++;
            for (int j = i; j < p->handSize - 1; j++)
                p->hand[j] = p->hand[j+1];
            p->handSize--;
            printf("Energy dipasang!\n");
            return;
        }
    }
    printf("Tidak ada Energy!\n");
}

void gainExp(Pokemon *p, int exp) {
    p->exp += exp;
    if (p->exp >= p->level * 100) {
        p->level++;
        p->exp = 0;
        p->hp += 10;
        p->atk += 5;
        printf("LEVEL UP! Level %d\n", p->level);
    }
}

void attack(Player *attacker, Player *defender) {
    if (!attacker->hasActive || !defender->hasActive) return;

    if (attacker->energy < attacker->active.cost) {
        printf("Energy kurang!\n");
        return;
    }

    defender->active.hp -= attacker->active.atk;
    printf("%s menyerang! Damage %d\n",
           attacker->active.name, attacker->active.atk);

    if (defender->active.hp <= 0) {
        printf("%s KNOCK OUT!\n", defender->active.name);
        defender->hasActive = 0;
        gainExp(&attacker->active, 50);
    }
}

// ================= MAIN =================
int main() {
    srand(time(NULL));

    Player p1, p2;
    initDeck(&p1);
    initDeck(&p2);

    int turn = 1;
    int choice;

    printf("=== POKEMON TCG (C VERSION) ===\n");

    while (1) {
        Player *p = (turn == 1) ? &p1 : &p2;
        Player *e = (turn == 1) ? &p2 : &p1;

        printf("\n--- PLAYER %d TURN ---\n", turn);
        drawCard(p);

        if (p->hasActive)
            printf("Active: %s | HP:%d | Energy:%d\n",
                   p->active.name, p->active.hp, p->energy);
        else
            printf("Belum ada Pokemon aktif\n");

        printf("1. Lihat Hand\n");
        printf("2. Mainkan Pokemon\n");
        printf("3. Pasang Energy\n");
        printf("4. Attack\n");
        printf("5. End Turn\n");
        printf("Pilih: ");
        scanf("%d", &choice);

        if (choice == 1) showHand(p);
        else if (choice == 2) {
            showHand(p);
            int idx;
            printf("Pilih kartu: ");
            scanf("%d", &idx);
            playPokemon(p, idx-1);
        }
        else if (choice == 3) attachEnergy(p);
        else if (choice == 4) attack(p, e);
        else if (choice == 5) turn = (turn == 1) ? 2 : 1;

        if (!p2.hasActive && p2.deckSize == 0) {
            printf("\nPLAYER 1 MENANG!\n");
            break;
        }
        if (!p1.hasActive && p1.deckSize == 0) {
            printf("\nPLAYER 2 MENANG!\n");
            break;
        }
    }

    return 0;
}
