import java.util.Scanner;

public class SmartScreenTimeMonitor {

    public static void main(String[] args) {

        Scanner scanner = new Scanner(System.in);

        System.out.println("===========================================");
        System.out.println("      SMART SCREEN TIME MONITOR");
        System.out.println("===========================================");

        System.out.print("Enter Child Name: ");
        String name = scanner.nextLine();

        System.out.print("Enter Age: ");
        int age = scanner.nextInt();

        System.out.print("Mobile Usage (minutes): ");
        int mobile = scanner.nextInt();

        System.out.print("TV Watching (minutes): ");
        int tv = scanner.nextInt();

        System.out.print("Video Game Time (minutes): ");
        int game = scanner.nextInt();

        System.out.print("Study Time (minutes): ");
        int study = scanner.nextInt();

        System.out.print("Outdoor Play Time (minutes): ");
        int play = scanner.nextInt();

        int totalScreen = mobile + tv + game;

        int score = 100;

        if (totalScreen > 120)
            score -= 30;

        if (study < 60)
            score -= 20;

        if (play < 45)
            score -= 20;

        System.out.println("\n========== DAILY REPORT ==========");
        System.out.println("Child Name      : " + name);
        System.out.println("Age             : " + age);
        System.out.println("Total Screen    : " + totalScreen + " minutes");
        System.out.println("Study Time      : " + study + " minutes");
        System.out.println("Outdoor Play    : " + play + " minutes");
        System.out.println("Health Score    : " + score + "/100");

        System.out.println("\nSuggestions:");

        if (totalScreen > 120) {
            System.out.println("- Reduce screen time.");
            System.out.println("- Take a 20-minute break after every hour.");
        } else {
            System.out.println("- Great screen time management!");
        }

        if (study < 60)
            System.out.println("- Study at least 1 hour daily.");

        if (play < 45)
            System.out.println("- Spend more time playing outdoors.");

        System.out.println("\nHealthy Activities");
        System.out.println("✔ Read a story book");
        System.out.println("✔ Draw a picture");
        System.out.println("✔ Play outdoor games");
        System.out.println("✔ Help your parents");
        System.out.println("✔ Drink enough water");
        System.out.println("✔ Sleep 8-10 hours");

        System.out.println("\nReward:");

        if (score >= 90)
            System.out.println("🏆 Gold Star");
        else if (score >= 75)
            System.out.println("🥈 Silver Star");
        else if (score >= 60)
            System.out.println("🥉 Bronze Star");
        else
            System.out.println("⭐ Keep improving tomorrow!");

        System.out.println("\nThank you for using Smart Screen Time Monitor.");

        scanner.close();
    }
}
