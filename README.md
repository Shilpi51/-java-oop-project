# -java-oop-project
public interface Transactionable {

    void performTransaction();

}
public abstract class BankAccount {

    // Encapsulation
    private int accountNumber;
    private String ownerName;
    private double balance;

    // Constructor
    public BankAccount(int accountNumber, String ownerName, double balance) {
        this.accountNumber = accountNumber;
        this.ownerName = ownerName;
        this.balance = balance;
    }

    // Getter methods
    public int getAccountNumber() {
        return accountNumber;
    }

    public String getOwnerName() {
        return ownerName;
    }

    public double getBalance() {
        return balance;
    }

    // Deposit method
    public void deposit(double amount) throws InvalidAmountException {

        if (amount <= 0) {
            throw new InvalidAmountException("Amount must be greater than zero");
        }

        balance += amount;
        System.out.println("Deposit successful!");
    }

    // Abstract method
    public abstract void withdraw(double amount)
            throws InsufficientBalanceException, InvalidAmountException;

    // Display account details
    public void displayDetails() {

        System.out.println("Account Number: " + accountNumber);
        System.out.println("Owner Name: " + ownerName);
        System.out.println("Balance: " + balance);
    }

    // Protected method to update balance
    protected void updateBalance(double newBalance) {
        balance = newBalance;
    }
}
public class InvalidAmountException extends Exception {

    public InvalidAmountException(String message) {
        super(message);
    }
}
public class InsufficientBalanceException extends Exception {

    public InsufficientBalanceException(String message) {
        super(message);
    }
}
public class SavingsAccount extends BankAccount
        implements Transactionable {

    private static final double MIN_BALANCE = 1000;

    public SavingsAccount(int accountNumber, String ownerName, double balance) {
        super(accountNumber, ownerName, balance);
    }

    @Override
    public void withdraw(double amount)
            throws InsufficientBalanceException, InvalidAmountException {

        if (amount <= 0) {
            throw new InvalidAmountException("Invalid withdrawal amount");
        }

        if (getBalance() - amount < MIN_BALANCE) {
            throw new InsufficientBalanceException(
                    "Minimum balance of 1000 must be maintained");
        }

        updateBalance(getBalance() - amount);
        System.out.println("Savings withdrawal successful!");
    }

    @Override
    public void performTransaction() {
        System.out.println("Savings account transaction");
    }
}
