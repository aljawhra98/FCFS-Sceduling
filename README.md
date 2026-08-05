# FCFS-Scedulingclass Process:
    def __init__(self, name, arrival_time, burst_time):
        self.name = name
        self.arrival_time = arrival_time
        self.burst_time = burst_time

# Func: Calc wt // tat // and rt for each process
def calculate_times(processes):
    waiting_time = []
    turnaround_time = []
    response_time = []
    current_time = 0

    for process in processes:
        # If current time is less than the AT, wait until the process arrives
        if current_time < process.arrival_time:
            current_time = process.arrival_time

        # Calc WT
        waiting_time.append(current_time - process.arrival_time)

        # Calc TAT
        turnaround_time.append(waiting_time[-1] + process.burst_time)

        # Calc RT
        response_time.append(waiting_time[-1])

        # CT
        current_time += process.burst_time

    return waiting_time, turnaround_time, response_time

# Func: Average
def average(times):
    return sum(times) / len(times)

# Func: main()
def main():
    num_processes = int(input("Enter number of processes: "))
    processes = []
    for _ in range(num_processes):
        data = input("Enter process name, AT, and BT (P1 0 5): ").split()
        name = data[0]
        arrival_time = int(data[1])
        burst_time = int(data[2])
        processes.append(Process(name, arrival_time, burst_time))

    # sort processes by AT
    processes.sort(key=lambda x: x.arrival_time)

    waiting_time, turnaround_time, response_time = calculate_times(processes)

    print("\nProcess\tArrival Time\tBurst Time\tWaiting Time\tTurnaround Time\tResponse Time")
    for i, process in enumerate(processes):
        print(f"{process.name}\t{process.arrival_time}\t\t{process.burst_time}\t\t{waiting_time[i]}\t\t{turnaround_time[i]}\t\t{response_time[i]}")

    avg_turnaround_time = average(turnaround_time)
    avg_response_time = average(response_time)

    print(f"Average Turnaround Time: {avg_turnaround_time:.2f}")
    print(f"Average Response Time: {avg_response_time:.2f}")

if __name__ == "__main__":
    main()
