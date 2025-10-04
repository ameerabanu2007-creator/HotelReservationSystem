import java.util.*;

// ---------------- Room ----------------
class Room {
    private int roomNumber;
    private String type;
    private double price;
    private boolean isAvailable = true;

    public Room(int roomNumber, String type, double price) {
        this.roomNumber = roomNumber;
        this.type = type;
        this.price = price;
    }

    public int getRoomNumber() { return roomNumber; }
    public double getPrice() { return price; }
    public boolean isAvailable() { return isAvailable; }
    public void book() { isAvailable = false; }
    public void release() { isAvailable = true; }

    public String toString() {
        return "Room " + roomNumber + " (" + type + "), Price: $" + price + " - " +
                (isAvailable ? "Available" : "Booked");
    }
}

// ---------------- Customer ----------------
class Customer {
    protected int id;
    protected String name;
    protected String phone;

    public Customer(int id, String name, String phone) {
        this.id = id; this.name = name; this.phone = phone;
    }

    public int getId() { return id; }
    public String getName() { return name; }
    public double getDiscountRate() { return 0; }
}

// ---------------- PremiumCustomer ----------------
class PremiumCustomer extends Customer {
    private double discountRate;
    private int loyaltyPoints;

    public PremiumCustomer(int id, String name, String phone, double discountRate) {
        super(id, name, phone);
        this.discountRate = discountRate;
        this.loyaltyPoints = 0;
    }

    @Override
    public double getDiscountRate() { return discountRate; }
}

// ---------------- Booking ----------------
class Booking {
    private int bookingId;
    private Customer customer;
    private Room room;
    private String checkInDate, checkOutDate;
    private boolean confirmed;

    public Booking(int bookingId, Customer customer, Room room, String checkInDate, String checkOutDate) {
        this.bookingId = bookingId;
        this.customer = customer;
        this.room = room;
        this.checkInDate = checkInDate;
        this.checkOutDate = checkOutDate;
        this.confirmed = false;
    }

    public int getBookingId() { return bookingId; }
    public Room getRoom() { return room; }
    public Customer getCustomer() { return customer; }
    public boolean isConfirmed() { return confirmed; }

    public void confirm() {
        if(room.isAvailable()) {
            room.book();
            confirmed = true;
        }
    }

    public void cancel() {
        if(confirmed) {
            room.release();
            confirmed = false;
        }
    }

    public String toString() {
        return "Booking ID: " + bookingId + ", Customer: " + customer.getName() +
                ", Room: " + room.getRoomNumber() +
                ", Status: " + (confirmed ? "Confirmed" : "Pending");
    }
}

// ---------------- Bill ----------------
class Bill {
    private int billId;
    private Booking booking;
    private double total;

    public Bill(int billId, Booking booking) {
        this.billId = billId;
        this.booking = booking;
        calculateTotal();
    }

    private void calculateTotal() {
        double base = booking.getRoom().getPrice();
        double discount = base * booking.getCustomer().getDiscountRate();
        double tax = 0.1 * (base - discount); // 10% tax
        total = base - discount + tax;
    }

    public String generate() {
        return "Bill ID: " + billId + ", Customer: " + booking.getCustomer().getName() +
                ", Room: " + booking.getRoom().getRoomNumber() +
                ", Total: $" + total;
    }
}

// ---------------- Hotel ----------------
class Hotel {
    private List<Room> rooms = new ArrayList<>();
    private List<Customer> customers = new ArrayList<>();
    private List<Booking> bookings = new ArrayList<>();

    public void addRoom(Room room) { rooms.add(room); }
    public void addCustomer(Customer c) { customers.add(c); }

    public void displayRooms() {
        for(Room r : rooms) {
            System.out.println(r);
        }
    }

    public void makeReservation(Customer c, Room r, String checkIn, String checkOut) {
        Booking b = new Booking(bookings.size()+1, c, r, checkIn, checkOut);
        b.confirm();
        bookings.add(b);
        if(b.isConfirmed()) {
            System.out.println("Booking Confirmed!\n" + b);
            Bill bill = new Bill(bookings.size(), b);
            System.out.println(bill.generate());
        } else {
            System.out.println("Booking Failed! Room not available.");
        }
    }

    public void cancelReservation(int bookingId) {
        for(Booking b : bookings) {
            if(b.getBookingId() == bookingId) {
                b.cancel();
                System.out.println("Booking Cancelled: " + b);
                return;
            }
        }
        System.out.println("Booking not found.");
    }

    public Room findRoom(int roomNumber) {
        for(Room r : rooms) {
            if(r.getRoomNumber() == roomNumber) return r;
        }
        return null;
    }

    public Customer findCustomer(int id) {
        for(Customer c : customers) {
            if(c.getId() == id) return c;
        }
        return null;
    }
}

// ---------------- Main Menu ----------------
public class HotelReservationSystem {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Hotel hotel = new Hotel();

        while(true) {
            System.out.println("\n--- Hotel Reservation System ---");
            System.out.println("1. Add Room");
            System.out.println("2. Add Customer");
            System.out.println("3. Make Reservation");
            System.out.println("4. Cancel Reservation");
            System.out.println("5. Display Rooms");
            System.out.println("6. Exit");
            System.out.print("Enter choice: ");
            int choice = sc.nextInt();

            switch(choice) {
                case 1:
                    System.out.print("Enter Room Number: ");
                    int rNo = sc.nextInt();
                    System.out.print("Enter Room Type: ");
                    String type = sc.next();
                    System.out.print("Enter Price: ");
                    double price = sc.nextDouble();
                    hotel.addRoom(new Room(rNo, type, price));
                    System.out.println("Room Added!");
                    break;

                case 2:
                    System.out.print("Enter Customer ID: ");
                    int id = sc.nextInt();
                    System.out.print("Enter Name: ");
                    String name = sc.next();
                    System.out.print("Enter Phone: ");
                    String phone = sc.next();
                    System.out.print("Premium Customer? (yes/no): ");
                    String ans = sc.next();
                    if(ans.equalsIgnoreCase("yes")) {
                        System.out.print("Enter Discount Rate (0.1 for 10%): ");
                        double disc = sc.nextDouble();
                        hotel.addCustomer(new PremiumCustomer(id, name, phone, disc));
                    } else {
                        hotel.addCustomer(new Customer(id, name, phone));
                    }
                    System.out.println("Customer Added!");
                    break;

                case 3:
                    System.out.print("Enter Customer ID: ");
                    int cId = sc.nextInt();
                    Customer c = hotel.findCustomer(cId);
                    if(c == null) {
                        System.out.println("Customer not found!");
                        break;
                    }
                    System.out.print("Enter Room Number: ");
                    int rn = sc.nextInt();
                    Room r = hotel.findRoom(rn);
                    if(r == null) {
                        System.out.println("Room not found!");
                        break;
                    }
                    System.out.print("Enter Check-in Date: ");
                    String ci = sc.next();
                    System.out.print("Enter Check-out Date: ");
                    String co = sc.next();
                    hotel.makeReservation(c, r, ci, co);
                    break;

                case 4:
                    System.out.print("Enter Booking ID to Cancel: ");
                    int bid = sc.nextInt();
                    hotel.cancelReservation(bid);
                    break;

                case 5:
                    hotel.displayRooms();
                    break;

                case 6:
                    System.out.println("Exiting... Goodbye!");
                    System.exit(0);
            }
        }
    }
}<img width="869" height="601" alt="image" src="https://github.com/user-attachments/assets/ac5badb4-5ae1-4b0c-8b8c-c169bc27d060" />
