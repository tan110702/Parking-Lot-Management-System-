# Parking-Lot-Management-System-
A simple C program that manages parking using linked lists. It lets you add, remove, search, and display parked vehicles. The system also uses file handling to save and load parking data easily.

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Vehicle {
    char number[20];
    char owner[30];
    struct Vehicle *next;
};

struct Vehicle *head = NULL;

void parkVehicle() {
    struct Vehicle *newV = (struct Vehicle*)malloc(sizeof(struct Vehicle));
    printf("\nEnter vehicle number: ");
    scanf("%s", newV->number);
    printf("Enter owner name: ");
    scanf("%s", newV->owner);
    newV->next = NULL;

    if (head == NULL)
        head = newV;
    else {
        struct Vehicle *temp = head;
        while (temp->next != NULL)
            temp = temp->next;
        temp->next = newV;
    }

    printf("Vehicle parked successfully!\n");
}

void removeVehicle() {
    char num[20];
    printf("\nEnter vehicle number to remove: ");
    scanf("%s", num);

    struct Vehicle *temp = head, *prev = NULL;

    while (temp != NULL && strcmp(temp->number, num) != 0) {
        prev = temp;
        temp = temp->next;
    }

    if (temp == NULL)
        printf("Vehicle not found!\n");
    else {
        if (prev == NULL)
            head = temp->next;
        else
            prev->next = temp->next;
        free(temp);
        printf("Vehicle removed successfully!\n");
    }
}

void displayVehicles() {
    struct Vehicle *temp = head;
    if (temp == NULL)
        printf("\nNo vehicles parked.\n");
    else {
        printf("\n--- Parked Vehicles ---\n");
        while (temp != NULL) {
            printf("Number: %s | Owner: %s\n", temp->number, temp->owner);
            temp = temp->next;
        }
    }
}

int main() {
    int choice;
    do {
        printf("\n--- Parking Lot Menu ---\n");
        printf("1. Park Vehicle\n");
        printf("2. Remove Vehicle\n");
        printf("3. Display Vehicles\n");
        printf("4. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1: parkVehicle(); break;
            case 2: removeVehicle(); break;
            case 3: displayVehicles(); break;
            case 4: printf("Exiting...\n"); break;
            default: printf("Invalid choice!\n");
        }
    } while (choice != 4 );

    return 0;
}
