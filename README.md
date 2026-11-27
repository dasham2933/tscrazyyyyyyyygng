# State Bank of India - Student Learning Banking System

An educational, student-friendly Java console banking application designed strictly around the university curriculum (Lectures 1 to 60) and customized for Indian students and Indian banking norms. It demonstrates core Java concepts ranging from Object-Oriented Programming and Collections to Multithreading, JDBC Persistence, Stream API Analytics, and File Handling.

---

## Key Highlights

- **Indian Banking Context & Currency**:
  - Currency: Indian Rupees (`Rs.` / `INR`).
  - Bank Identity: State Bank of India (Student Practice Branch, IFSC: `SBIN0001234`).
  - Reserve Bank of India (RBI) Regulations: Rs. 1,000 minimum balance for Savings accounts (4.0% p.a. interest) and Rs. 50,000 overdraft limit for Current accounts.
  - ATM Cash Dispenser: Multi-dimensional array handling standard Indian currency notes (`Rs. 500`, `Rs. 200`, `Rs. 100`, `Rs. 50`).
  - Telecom Validation: Indian 10-digit mobile phone numbers starting with 6, 7, 8, or 9.
- **Student-Friendly Data Types**: Uses standard `double` for currency and arithmetic instead of complex `BigDecimal` calculations.
- **Dual Persistence Modes**:
  - **Online Mode**: Full CRUD persistence with MySQL database and JDBC `PreparedStatement`.
  - **Offline Mode**: If MySQL is not installed or running, the system automatically starts in In-Memory Collections and File Storage mode, ensuring zero crashes on student laptops.
- **Syllabus Coverage**: Cleanly implements topics from every lecture module (OOP, Strings, Exceptions, Collections, Threads, JDBC, Streams, File I/O).
- **Viva Preparation Included**: Contains a dedicated questions and answers guide (`docs/Viva_Questions_and_Answers.md`) to help students ace continuous assessments and final evaluations.

---

## Package Architecture

```
src/
├── model/        - Domain entities (Account, SavingsAccount, CurrentAccount, Customer, Transaction, Comparators)
├── service/      - Business logic and contracts (IBankService, BankService, Stream Analytics)
├── dao/          - Data Access Objects (DBConnection, AccountDAO, BankingOperationDAO, TransactionDAO)
├── thread/       - Concurrency demonstration (ConcurrentTransactionDemo)
├── util/         - File I/O utilities (FileHandler for statements and CSV backup/restore)
├── exception/    - Custom checked and unchecked exceptions (InsufficientBalance, AccountNotFound, etc.)
└── main/         - Console User Interface (BankingApplication)
```

---

## Syllabus Lecture-by-Lecture Topic Mapping

| Module & Evaluation Checkpoint | Lecture Range | Syllabus Topic | Implementation in Project | Code Location |
| :--- | :--- | :--- | :--- | :--- |
| **Continuous Evaluation 1 (CE-1)** | **Lect. 1-5** | Classes, Objects, Constructors, `this`, `static`, Static Blocks, Inheritance, Polymorphism, Abstraction, Interfaces | `Account` abstract class extended by `SavingsAccount` and `CurrentAccount`. `Customer` model. `IBankService` interface contract. `totalAccountsCreated` static counter and static initialization block. | [Account.java](file:///d:/Projects/Banking%20System/src/model/Account.java), [SavingsAccount.java](file:///d:/Projects/Banking%20System/src/model/SavingsAccount.java), [CurrentAccount.java](file:///d:/Projects/Banking%20System/src/model/CurrentAccount.java), [Customer.java](file:///d:/Projects/Banking%20System/src/model/Customer.java), [IBankService.java](file:///d:/Projects/Banking%20System/src/service/IBankService.java) |
| **Continuous Evaluation 1 (CE-1)** | **Lect. 6-9** | 2D Arrays, String Immutability, Pool, Formatting, `StringBuilder`, Wrappers | ATM Cash Dispenser 2D array vault (`int[][] CASH_VAULT`). `StringBuilder` in passbook generation. Regex validation for 10-digit Indian phones. Wrapper parsing (`Integer.parseInt`, `Double.parseDouble`). | [CashDispenser.java](file:///d:/Projects/Banking%20System/src/util/CashDispenser.java), [FileHandler.java](file:///d:/Projects/Banking%20System/src/util/FileHandler.java), [Customer.java](file:///d:/Projects/Banking%20System/src/model/Customer.java) |
| **Continuous Evaluation 1 (CE-1)** | **Lect. 10-12** | Checked & Unchecked Exceptions, `try`, `catch`, `finally`, multi-catch, `throw`/`throws`, Custom Exceptions | Custom checked exceptions `AccountNotFoundException`, `InsufficientBalanceException`, `InvalidAmountException`, and unchecked `DataAccessException`. Try-with-resources and multi-catch. | [InsufficientBalanceException.java](file:///d:/Projects/Banking%20System/src/exception/InsufficientBalanceException.java), [BankingApplication.java](file:///d:/Projects/Banking%20System/src/main/BankingApplication.java) |
| **Continuous Evaluation 1 (CE-1)** | **Lect. 13-15** | Integrated Practice, Console I/O, Debugging, Input Validation, Test Case Structures | Defensive input validation methods `readInt()` and `readDouble()` preventing `InputMismatchException`. Automated unit tests in JUnit 5. | [BankingApplication.java](file:///d:/Projects/Banking%20System/src/main/BankingApplication.java), [SavingsAccountTest.java](file:///d:/Projects/Banking%20System/test/model/SavingsAccountTest.java) |
| **Continuous Evaluation 2 (CE-2)** | **Lect. 16-19** | Collections Framework: `ArrayList`, `HashSet`, `TreeSet` | `ArrayList<Account>` for ordered storage. `HashSet<String>` for unique customer emails. `TreeSet<Account>` for automatically sorted unique accounts. | [BankService.java](file:///d:/Projects/Banking%20System/src/service/BankService.java) |
| **Continuous Evaluation 2 (CE-2)** | **Lect. 20-22** | `HashMap`, `TreeMap`, `Queue`/`Deque`, `PriorityQueue`, `Iterator`, `ListIterator` | `HashMap<Integer, Account>` for O(1) instant lookup. `TreeMap` for sorted key-value pairs. `PriorityQueue` for high-value transaction priority. FIFO `Queue<Transaction>`. Forward `Iterator` and reverse `ListIterator`. | [BankService.java](file:///d:/Projects/Banking%20System/src/service/BankService.java) |
| **Continuous Evaluation 2 (CE-2)** | **Lect. 23-25** | `Comparable`, `Comparator`, Sorting & Collections Utilities | Natural sorting via `Account implements Comparable<Account>`. Custom sorting via `BalanceComparator` (balance descending) and `CustomerNameComparator` (name alphabetical). | [Account.java](file:///d:/Projects/Banking%20System/src/model/Account.java), [BalanceComparator.java](file:///d:/Projects/Banking%20System/src/model/BalanceComparator.java), [CustomerNameComparator.java](file:///d:/Projects/Banking%20System/src/model/CustomerNameComparator.java) |
| **Continuous Evaluation 2 (CE-2)** | **Lect. 26-27** | Multithreading, `Thread`, `Runnable`, `start()`, `run()`, `sleep()`, `join()`, `interrupt()` | `WithdrawalTask implements Runnable` executed across parallel `Thread` objects with `Thread.sleep()`, `join()`, and thread interruption cancellation demo. | [ConcurrentTransactionDemo.java](file:///d:/Projects/Banking%20System/src/thread/ConcurrentTransactionDemo.java), [BankingApplication.java](file:///d:/Projects/Banking%20System/src/main/BankingApplication.java) |
| **Continuous Evaluation 2 (CE-2)** | **Lect. 28-29** | Thread Lifecycle States (`NEW`, `RUNNABLE`, `TIMED_WAITING`, `TERMINATED`), Daemon Threads, Priorities | State inspection with `thread.getState()`, `thread.getPriority()`, and a background auditing daemon thread with `thread.setDaemon(true)`. | [ConcurrentTransactionDemo.java](file:///d:/Projects/Banking%20System/src/thread/ConcurrentTransactionDemo.java), [InterThreadCommunicationDemo.java](file:///d:/Projects/Banking%20System/src/thread/InterThreadCommunicationDemo.java) |
| **Continuous Evaluation 2 (CE-2)** | **Lect. 30-31** | Shared Data, Race Conditions, Critical Sections, `synchronized` Methods, Intrinsic Locks | Synchronized `deposit()` and `withdraw()` in `Account.java` preventing race conditions during simultaneous ATM and NetBanking access. | [Account.java](file:///d:/Projects/Banking%20System/src/model/Account.java), [ConcurrentTransactionDemo.java](file:///d:/Projects/Banking%20System/src/thread/ConcurrentTransactionDemo.java) |
| **Continuous Assessment 3 (CA-3)** | **Lect. 32-33** | Inter-Thread Communication: `wait()`, `notify()`, `notifyAll()`, Guarded Blocks | Guarded while-loop where a student fee withdrawal thread calls `wait()` when balance is low, and a scholarship deposit thread supplies funds and calls `notifyAll()`. | [InterThreadCommunicationDemo.java](file:///d:/Projects/Banking%20System/src/thread/InterThreadCommunicationDemo.java) |
| **Continuous Assessment 3 (CA-3)** | **Lect. 34-36** | JDBC Architecture, Drivers, URL, `DriverManager`, `Connection`, Offline Fallback | MySQL driver registration, `DriverManager.getConnection()`, and auto-detection fallback for offline environments. | [DBConnection.java](file:///d:/Projects/Banking%20System/src/dao/DBConnection.java), [schema.sql](file:///d:/Projects/Banking%20System/database/schema.sql) |
| **Continuous Assessment 3 (CA-3)** | **Lect. 37-39** | `PreparedStatement`, Parameter Binding (`?`), Atomic Transactions (`commit`/`rollback`) | PreparedStatement with parameter binding. Atomic transaction transfer committing or rolling back sender debit and receiver credit. | [AccountDAO.java](file:///d:/Projects/Banking%20System/src/dao/AccountDAO.java), [BankingOperationDAO.java](file:///d:/Projects/Banking%20System/src/dao/BankingOperationDAO.java) |
| **Continuous Assessment 3 (CA-3)** | **Lect. 40-42** | CRUD Operations, `ResultSet` Cursor Iteration, Typed Getters, Object Mapping | Create, Read, Update, Delete queries using `rs.next()`, typed getters (`rs.getInt()`, `rs.getDouble()`), and Java-object mapping. | [AccountDAO.java](file:///d:/Projects/Banking%20System/src/dao/AccountDAO.java), [TransactionDAO.java](file:///d:/Projects/Banking%20System/src/dao/TransactionDAO.java) |
| **Continuous Assessment 3 (CA-3)** | **Lect. 43-44** | Lambda Expressions, Functional Interfaces, Method References | Lambda predicates `a -> a.getBalance() >= min` and method references `Account::getBalance`. | [BankService.java](file:///d:/Projects/Banking%20System/src/service/BankService.java), [BankingApplication.java](file:///d:/Projects/Banking%20System/src/main/BankingApplication.java) |
| **Continuous Assessment 3 (CA-3)** | **Lect. 45-46** | Stream Pipelines: `filter()`, `mapToDouble()`, `sorted()`, `distinct()`, `limit()`, `skip()`, `sum()`, `count()`, `collect()` | Bank analytics reports: filtering high balances, total deposits calculation via `sum()`, top 3 accounts via `sorted().limit(3)`, unique types via `distinct()`, and `skip()`. | [BankService.java](file:///d:/Projects/Banking%20System/src/service/BankService.java) |
| **Continuous Assessment 3 (CA-3)** | **Lect. 47-48** | Introductory Generics, Type Safety, Diamond Operator `<>`, Bounded Wildcards `List<? extends Account>` | Diamond operator `<>`, generic collections, and generic methods with upper-bounded wildcards computing aggregate balance. | [DataUtils.java](file:///d:/Projects/Banking%20System/src/util/DataUtils.java) |
| **Continuous Assessment 3 (CA-3)** | **Lect. 49-51** | Character Streams, Byte Streams, `StreamTokenizer` | Text passbook statements via Character Streams, binary `.dat` file persistence via raw Byte Streams, and lexical token parsing with `StreamTokenizer`. | [FileHandler.java](file:///d:/Projects/Banking%20System/src/util/FileHandler.java) |
| **Continuous Assessment 3 (CA-3)** | **Lect. 52-54** | File Handling + Collections Integration: Text/CSV Read-Write, Serialization Basics (`Serializable`, `ObjectOutputStream`, `ObjectInputStream`) | Exporting accounts collection to CSV and importing CSV lines; binary object graph serialization with `ObjectOutputStream` and `ObjectInputStream`. | [FileHandler.java](file:///d:/Projects/Banking%20System/src/util/FileHandler.java) |
| **Continuous Assessment 4 (CA-4)** | **Lect. 55-60** | Unit VI: Guided Java Project, Working Prototype, Testing, Refinement, Documentation, and Viva Voce | Layered architecture, 17-option interactive menu, dual persistence mode, JUnit 5 unit tests, comprehensive viva guide, and 150 project titles. | [BankingApplication.java](file:///d:/Projects/Banking%20System/src/main/BankingApplication.java), [Viva_Questions_and_Answers.md](file:///d:/Projects/Banking%20System/docs/Viva_Questions_and_Answers.md), [150_Student_Project_Ideas.md](file:///d:/Projects/Banking%20System/docs/150_Student_Project_Ideas.md) |

For the complete in-depth classroom guide with code snippets and line references, see [docs/Syllabus_Mapping.md](docs/Syllabus_Mapping.md).
For the 50-mark four-phase evaluation guide with all system, class, sequence, ER, and flowchart diagrams, see [docs/Project_Evaluation_Phases_and_Diagrams.md](docs/Project_Evaluation_Phases_and_Diagrams.md).

---

## How to Build and Run

### Option 1: Using PowerShell / Command Prompt

1. **Compile all source files**:
   ```powershell
   javac -cp "lib\mysql-connector-j-9.7.0.jar" -d target\classes (Get-ChildItem -Path src -Recurse -Filter *.java | ForEach-Object { $_.FullName })
   ```

2. **Run the console application**:
   ```powershell
   java -cp "target\classes;lib\mysql-connector-j-9.7.0.jar" main.BankingApplication
   ```

### Option 2: Using Any IDE (IntelliJ IDEA / Eclipse / VS Code)

1. Open the project folder in your IDE.
2. Add `lib/mysql-connector-j-9.7.0.jar` to your Project Libraries / Classpath.
3. Open `src/main/BankingApplication.java` and click **Run**.

---

## Interactive Menu Features

1. **Create Savings Account**: Demonstrates inheritance, constructor chaining, and interest rate rules.
2. **Create Current Account**: Demonstrates overdraft limits and polymorphism.
3. **Deposit Money**: Safe deposit with input validation and `synchronized` execution.
4. **Withdraw Money**: Enforces minimum balance for Savings and overdraft limits for Current accounts.
5. **Check Balance**: Instant O(1) balance lookup via `HashMap`.
6. **Display All Accounts**: Iterates over `ArrayList` using `Iterator<Account>`.
7. **Fund Transfer**: Atomic transfer with database commit and rollback safety.
8. **Delete Account**: Removes records from memory and database.
9. **View Transaction History**: Displays passbook entries for any account.
10. **Export Passbook to Text File**: Creates a formatted statement using `StringBuilder` and `BufferedWriter`.
11. **Bank Reports and Analytics (Stream API)**: High-balance filtering, total deposit calculation, top 3 accounts.
12. **Sort Accounts**: Demonstrates `Comparable` natural sorting and custom `Comparator` sorting.
13. **Run Concurrency Simulation**: Spawns concurrent threads to prove how `synchronized` prevents race conditions.
14. **Backup and Restore (CSV)**: Exports and imports all accounts using `FileReader` and `FileWriter`.

---

## Database Configuration (Optional)

If MySQL is installed on your computer:
1. Run the database script [database/schema.sql](database/schema.sql) in MySQL.
2. Set your credentials in `config/database.properties`:
   ```properties
   db.url=jdbc:mysql://localhost:3306/banking_system
   db.user=root
   db.password=your_password
   ```
3. If MySQL is not running, the application automatically runs in **In-Memory & File Storage mode** without error.

---

## Viva Preparation

Check [docs/Viva_Questions_and_Answers.md](docs/Viva_Questions_and_Answers.md) for 20+ comprehensive viva questions with model answers covering OOP, Collections, Concurrency, JDBC, Streams, and File I/O.
