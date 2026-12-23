#include <stdio.h>
#include <string.h>

#define MAX 100

struct InventoryItem {
    int itemId;
    char name[35];
    char category[20];
    int stock;
    int reorderLevel;
    float price;
};

struct InventoryItem items[MAX];
int count = 0;

int searchById(int id) {
    for (int i = 0; i < count; i++) {
        if (items[i].itemId == id)
            return i;
    }
    return -1;
}

int searchByName(char name[]) {
    for (int i = 0; i < count; i++) {
        if (strcmp(items[i].name, name) == 0)
            return i;
    }
    return -1;
}

int findItem() {
    int choice, id;
    char name[35];

    printf("1. Search by ID\n2. Search by Name\n");
    printf("Enter choice: ");
    scanf("%d", &choice);

    if (choice == 1) {
        printf("Enter Item ID: ");
        scanf("%d", &id);
        return searchById(id);
    }
    else if (choice == 2) {
        printf("Enter Item Name: ");
        scanf(" %34[^\n]", name);
        return searchByName(name);
    }

    return -1;
}

void addItem() {
    struct InventoryItem temp;

    if (count >= MAX) {
        printf("Inventory is full!\n");
        return;
    }

    printf("Enter Item ID: ");
    scanf("%d", &temp.itemId);

    if (searchById(temp.itemId) != -1) {
        printf("Duplicate Item ID!\n");
        return;
    }

    printf("Enter Item Name: ");
    scanf(" %34[^\n]", temp.name);

    printf("Enter Category: ");
    scanf(" %19[^\n]", temp.category);

    printf("Enter Stock: ");
    scanf("%d", &temp.stock);

    printf("Enter Reorder Level: ");
    scanf("%d", &temp.reorderLevel);

    printf("Enter Price: ");
    scanf("%f", &temp.price);

    if (temp.stock < 0 || temp.reorderLevel < 0 || temp.price < 0) {
        printf("Invalid input!\n");
        return;
    }

    items[count++] = temp;
    printf("Item added successfully!\n");
}

void sellItem() {
    int index, quantity;

    index = findItem();

    if (index == -1) {
        printf("Item not found!\n");
        return;
    }

    printf("Enter quantity to sell: ");
    scanf("%d", &quantity);

    if (quantity <= 0)
        printf("Invalid quantity!\n");
    else if (quantity > items[index].stock)
        printf("Insufficient stock!\n");
    else {
        items[index].stock -= quantity;
        printf("Stock sold successfully!\n");
    }
}

void restockItem() {
    int index, quantity;

    index = findItem();

    if (index == -1) {
        printf("Item not found!\n");
        return;
    }

    printf("Enter quantity to restock: ");
    scanf("%d", &quantity);

    if (quantity <= 0)
        printf("Invalid quantity!\n");
    else {
        items[index].stock += quantity;
        printf("Stock updated successfully!\n");
    }
}

void reorderReport() {
    int found = 0;

    printf("\n--- REORDER REPORT ---\n");

    for (int i = 0; i < count; i++) {
        if (items[i].stock <= items[i].reorderLevel) {
            int quantity = items[i].reorderLevel * 2 - items[i].stock;

            printf("\nItem ID: %d\n", items[i].itemId);
            printf("Name: %s\n", items[i].name);
            printf("Current Stock: %d\n", items[i].stock);
            printf("Reorder Level: %d\n", items[i].reorderLevel);
            printf("Suggested Restock: %d\n", quantity);

            found = 1;
        }
    }

    if (!found)
        printf("No items require restocking.\n");
}

void inventoryValue() {
    float total = 0;

    for (int i = 0; i < count; i++) {
        total += items[i].stock * items[i].price;
    }

    printf("Total Inventory Value = Rs. %.2f\n", total);
}

void displayItems() {
    if (count == 0) {
        printf("Inventory is empty!\n");
        return;
    }

    printf("\n--- INVENTORY DETAILS ---\n");

    for (int i = 0; i < count; i++) {
        printf("\nID: %d\n", items[i].itemId);
        printf("Name: %s\n", items[i].name);
        printf("Category: %s\n", items[i].category);
        printf("Stock: %d\n", items[i].stock);
        printf("Reorder Level: %d\n", items[i].reorderLevel);
        printf("Price: Rs. %.2f\n", items[i].price);
    }
}

int main() {
    int choice;

    do {
        printf("\n===== STORE INVENTORY MANAGEMENT =====\n");
        printf("1. Add Item\n");
        printf("2. Sell/Issue Stock\n");
        printf("3. Restock Item\n");
        printf("4. Reorder Report\n");
        printf("5. Total Inventory Value\n");
        printf("6. Display All Items\n");
        printf("7. Exit\n");

        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                addItem();
                break;
            case 2:
                sellItem();
                break;
            case 3:
                restockItem();
                break;
            case 4:
                reorderReport();
                break;
            case 5:
                inventoryValue();
                break;
            case 6:
                displayItems();
                break;
            case 7:
                printf("Exiting program...\n");
                break;
            default:
                printf("Invalid choice!\n");
        }

    } while (choice != 7);

    return 0;
}
