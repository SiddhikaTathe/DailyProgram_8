//# DailyProgram_8
#include <stdio.h>
#include <string.h>
#include <ctype.h>

void reverse(char *s, int left, int right) {
    while (left < right) {
        char temp = s[left];
        s[left] = s[right];
        s[right] = temp;
        left++;
        right--;
    }
}

void reverseWords(char *s) {
    int n = strlen(s);
    int i = 0, j = 0;
    while (i < n) {
        while (i < n && isspace(s[i])) i++;  
        while (i < n && !isspace(s[i])) s[j++] = s[i++];  
        while (i < n && isspace(s[i])) i++;   
        if (i < n) s[j++] = ' ';              
    }
    s[j] = '\0'; 
    n = j;
    reverse(s, 0, n - 1);
    int start = 0;
    for (i = 0; i <= n; i++) {
        if (s[i] == ' ' || s[i] == '\0') {
            reverse(s, start, i - 1);
            start = i + 1;
        }
    }
}

int main() {
    char s[10005];   
    printf("Enter a string: ");
    fgets(s, sizeof(s), stdin);
    size_t len = strlen(s);
    if (len > 0 && s[len - 1] == '\n')
        s[len - 1] = '\0';
    reverseWords(s);
    printf("Reversed: \"%s\"\n", s);
    return 0;
}
