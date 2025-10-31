# REVISEDCh08Exercise07.cpp
#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

int main() {
    const int NUM_CANDIDATES = 5;  // or any number you want
    string candidates[NUM_CANDIDATES];
    int votes[NUM_CANDIDATES];
    int totalVotes = 0;
    int winnerIndex = 0;

    // Input candidate names and votes
    for (int i = 0; i < NUM_CANDIDATES; i++) {
        cout << "Enter last name of candidate #" << (i + 1) << ": ";
        cin >> candidates[i];
        cout << "Enter number of votes for " << candidates[i] << ": ";
        cin >> votes[i];
        totalVotes += votes[i];
    }

    // Display header
    cout << "\nCandidate     Votes Received     % of Total Votes\n";
    cout << fixed << setprecision(2);

    // Display each candidate's results and find the winner
    for (int i = 0; i < NUM_CANDIDATES; i++) {
        double percentage = (static_cast<double>(votes[i]) / totalVotes) * 100;
        cout << left << setw(15) << candidates[i]
             << setw(18) << votes[i]
             << percentage << "%" << endl;

        if (votes[i] > votes[winnerIndex]) {
            winnerIndex = i;
        }
    }

    // Display total and winner
    cout << "\nTotal Votes: " << totalVotes << endl;
    cout << "The Winner of the Election is: " << candidates[winnerIndex] << endl;

    return 0;
}
