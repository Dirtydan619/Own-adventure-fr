#include <iostream>
#include <limits>

using namespace std;

// Function Prototypes
void showIntroduction();
int getPlayerChoice(int numChoices);

// Decision / Location Functions
void handleAirlock();
void handleBridge();
void handleEngineRoom();
void handleDistressSignal();
void handleAsteroidField();
void handleReactorCore();
void handleEscapePod();

// Ending Functions
void endingRescue();
void endingStranded();
void endingHero();
void endingExplosion();

int main() {
    showIntroduction();
    handleAirlock(); // Start the game at the first decision point
    return 0;
}

void showIntroduction() {
    cout << "========================================\n";
    cout << "       STARSHIP ECLIPSE: ADRIFT         \n";
    cout << "========================================\n\n";
    cout << "You wake up from cryosleep to the blaring sound of red-alert alarms.\n";
    cout << "The emergency lights flicker across the cold metal floor. Your ship,\n";
    cout << "the UCSS Eclipse, is damaged and drifting near an uncharted nebula.\n\n";
}

// Reusable helper function to validate player input
int getPlayerChoice(int numChoices) {
    int choice;
    while (true) {
        cout << "\nEnter your choice (1-" << numChoices << "): ";
        cin >> choice;

        // Check if input failed (e.g., user typed a letter) or is out of range
        if (cin.fail() || choice < 1 || choice > numChoices) {
            cin.clear(); // Clear error flag
            cin.ignore(numeric_limits<streamsize>::max(), '\n'); // Discard bad input
            cout << "Invalid input. Please enter a number between 1 and " << numChoices << ".\n";
        } else {
            return choice;
        }
    }
}

// --- CHOICE 1 ---
void handleAirlock() {
    cout << "--- THE AIRLOCK BAY ---\n";
    cout << "Smoke seeps from the corridor ahead. You need to figure out what happened.\n";
    cout << "1. Head up to the Command Bridge to check the ship's logs.\n";
    cout << "2. Climb down to the Engine Room to inspect the power core.\n";

    int choice = getPlayerChoice(2);
    cout << "\n";

    if (choice == 1) {
        handleBridge();
    } else {
        handleEngineRoom();
    }
}

// --- CHOICE 2 (Branch A) ---
void handleBridge() {
    cout << "--- THE COMMAND BRIDGE ---\n";
    cout << "The main viewport shows a swirling purple nebula. The console is flashing\n";
    cout << "with two urgent alerts: an incoming distress beacon and a collision warning.\n";
    cout << "1. Answer the mysterious distress signal.\n";
    cout << "2. Take manual control and steer through the nearby asteroid field.\n";

    int choice = getPlayerChoice(2);
    cout << "\n";

    if (choice == 1) {
        handleDistressSignal();
    } else {
        handleAsteroidField();
    }
}

// --- CHOICE 2 (Branch B) ---
void handleEngineRoom() {
    cout << "--- THE ENGINE ROOM ---\n";
    cout << "Sparks rain down from the ceiling. The main reactor is overheating rapidly,\n";
    cout << "and the blast doors are starting to seal.\n";
    cout << "1. Attempt to manually stabilize the reactor core.\n";
    cout << "2. Abandon the engines and sprint for the escape pods.\n";

    int choice = getPlayerChoice(2);
    cout << "\n";

    if (choice == 1) {
        handleReactorCore();
    } else {
        handleEscapePod();
    }
}

// --- CHOICE 3 (Sub-branches) ---
void handleDistressSignal() {
    cout << "--- THE DISTRESS SIGNAL ---\n";
    cout << "Static clears on the comms: 'This is the rescue cruiser Vanguard. Drop your\n";
    cout << "shields so we can lock onto your ship with a tractor beam!'\n";
    cout << "1. Trust them and lower the ship's shields.\n";
    cout << "2. Keep shields up and reroute power to communications to verify their ID.\n";

    int choice = getPlayerChoice(2);
    cout << "\n";

    if (choice == 1) {
        endingStranded(); // It was a trap!
    } else {
        endingRescue();   // Verified and safely rescued!
    }
}

void handleAsteroidField() {
    cout << "--- THE ASTEROID FIELD ---\n";
    cout << "Boulders the size of skyscrapers tumble past the hull. A massive asteroid\n";
    cout << "blocks your direct path out of the nebula.\n";
    cout << "1. Fire the remaining mining lasers to blast through it.\n";
    cout << "2. Cut engines and drift silently past it.\n";

    int choice = getPlayerChoice(2);
    cout << "\n";

    if (choice == 1) {
        endingExplosion();
    } else {
        endingRescue();
    }
}

void handleReactorCore() {
    cout << "--- THE REACTOR CORE ---\n";
    cout << "Heat radiates off the containment unit. Two override switches blink on the panel.\n";
    cout << "1. Pull the Blue Coolant Lever.\n";
    cout << "2. Pull the Red Emergency Vent Lever.\n";

    int choice = getPlayerChoice(2);
    cout << "\n";

    if (choice == 1) {
        endingHero();
    } else {
        endingExplosion();
    }
}

void handleEscapePod() {
    cout << "--- ESCAPE POD BAY ---\n";
    cout << "You strap into Pod 04 just as the bay doors seal. The launch console prompts you.\n";
    cout << "1. Launch immediately toward the nearest habitable moon.\n";
    cout << "2. Wait 30 seconds to download the ship's black-box data before launching.\n";

    int choice = getPlayerChoice(2);
    cout << "\n";

    if (choice == 1) {
        endingRescue();
    } else {
        endingStranded();
    }
}

// --- ENDING FUNCTIONS ---
void endingRescue() {
    cout << "=== ENDING: SAFE RETURN ===\n";
    cout << "Your quick thinking paid off! A passing federation patrol picks up your\n";
    cout << "beacon and brings you safely aboard. You survived! [YOU WIN]\n";
}

void endingHero() {
    cout << "=== ENDING: SAVIOR OF THE ECLIPSE ===\n";
    cout << "Liquid nitrogen floods the chamber, dropping the core temperature to safe\n";
    cout << "levels. Power is restored across the ship, saving the rest of the crew in\n";
    cout << "cryosleep. You are hailed as a hero! [TRUE ENDING - YOU WIN]\n";
}

void endingStranded() {
    cout << "=== ENDING: LOST IN SPACE ===\n";
    cout << "Your ship's systems go completely dark. With no power and no propulsion,\n";
    cout << "you are left drifting endlessly into the void. [GAME OVER]\n";
}

void endingExplosion() {
    cout << "=== ENDING: CRITICAL FAILURE ===\n";
    cout << "A blinding flash engulfs the hull as the ship's systems overload. Your journey\n";
    cout << "ends in a silent burst of light against the stars. [GAME OVER]\n";
}
