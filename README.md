public class Room {
	int roomNumber;
	String type;
	double price;
	boolean isBooked;
	public Room(int roomNumber,String type,double price) {
		this.roomNumber=roomNumber;
		this.price=price;
		this.type=type;
		this.isBooked=false;
	}
	public String toString() {
		return "Room" + roomNumber + "["+ type + "]- $"+price +"- "+(isBooked ? "Booked":"Available");
		
	}

}
public class Booking {
	    String customerName;
	    int roomNumber;
	    double amount;

	    public Booking(String customerName, int roomNumber, double amount) {
	        this.customerName = customerName;
	        this.roomNumber = roomNumber;
	        this.amount = amount;
	    }
	    public String toString() {
	        return "Booking -> Customer: " + customerName + ", Room: " + roomNumber + ", Amount: ₹" + amount;
	    }
	}
  import java.util.ArrayList;
import java.util.List;

public class Hotel {
    List<Room> rooms = new ArrayList<>();
    List<Booking> bookings = new ArrayList<>();

    public Hotel() {
        // Pre-load some rooms
        rooms.add(new Room(101, "Standard", 1500));
        rooms.add(new Room(102, "Deluxe", 2500));
        rooms.add(new Room(103, "Suite", 4000));
    }

    // 1. Show all rooms
    public void searchRooms() {
        for (Room r : rooms) {
            System.out.println(r);
        }
    }

    // 2. Book a room
    public void bookRoom(String customerName, int roomNumber) {
        for (Room r : rooms) {
            if (r.roomNumber == roomNumber && !r.isBooked) {
                r.isBooked = true;
                Booking booking = new Booking(customerName, roomNumber, r.price);
                bookings.add(booking);
                System.out.println("Room booked successfully for " + customerName);
                return;
            }
        }
        System.out.println("Room not available!");
    }

    // 3. Cancel booking
    public void cancelBooking(int roomNumber) {
        for (Booking b : bookings) {
            if (b.roomNumber == roomNumber) {
                bookings.remove(b);
                for (Room r : rooms) {
                    if (r.roomNumber == roomNumber) {
                        r.isBooked = false;
                    }
                }
                System.out.println("Booking cancelled for Room " + roomNumber);
                return;
            }
        }
        System.out.println("No booking found for this room!");
    }

    // 4. View all bookings
    public void viewBookings() {
        if (bookings.isEmpty()) {
            System.out.println("No bookings yet.");
        } else {
            for (Booking b : bookings) {
                System.out.println(b);
            }
        }
    }
}
import java.util.Scanner;

public class HotelReservationSystem {
	    public static void main(String[] args) {
	        Scanner sc = new Scanner(System.in);
	        Hotel hotel = new Hotel();

	        while (true) {
	            System.out.println("\n--- Hotel Reservation System ---");
	            System.out.println("1. Search Rooms");
	            System.out.println("2. Book Room");
	            System.out.println("3. Cancel Booking");
	            System.out.println("4. View Bookings");
	            System.out.println("5. Exit");
	            System.out.print("Enter choice: ");

	            int choice = sc.nextInt();
	            sc.nextLine();

	            switch (choice) {
	                case 1:
	                    hotel.searchRooms();
	                    break;

	                case 2:
	                    System.out.print("Enter your name: ");
	                    String name = sc.nextLine();
	                    System.out.print("Enter room number to book: ");
	                    int roomNo = sc.nextInt();
	                    hotel.bookRoom(name, roomNo);
	                    break;

	                case 3:
	                    System.out.print("Enter room number to cancel: ");
	                    int cancelNo = sc.nextInt();
	                    hotel.cancelBooking(cancelNo);
	                    break;

	                case 4:
	                    hotel.viewBookings();
	                    break;

	                case 5:
	                    System.out.println("Exiting... Thank you!");
	                    return;

	                default:
	                    System.out.println(" Invalid choice! Try again.");
	            }
	        }
	    }
	}




