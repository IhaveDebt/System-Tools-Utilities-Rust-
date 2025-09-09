use clap::{Parser, Subcommand};
use std::io::{self, Write};

#[derive(Parser)]
#[command(name = "SysTools CLI")]
#[command(about = "System Utilities in Rust")]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    /// Show running processes
    Processes,

    /// Analyze disk usage of a directory
    DiskUsage {
        #[arg(short, long)]
        path: String,
    },

    /// Launch a simple shell
    Shell,
}

fn main() {
    let cli = Cli::parse();

    match &cli.command {
        Commands::Processes => run_process_monitor(),
        Commands::DiskUsage { path } => run_disk_usage(path),
        Commands::Shell => run_shell(),
    }
}

// ----------------- Process Monitor -----------------
fn run_process_monitor() {
    use sysinfo::{System, SystemExt, ProcessExt};

    let mut sys = System::new_all();
    sys.refresh_all();

    println!("🧠 CPU & Memory Info:");
    println!("Total Memory: {} MB", sys.total_memory() / 1024);
    println!("Used Memory: {} MB", sys.used_memory() / 1024);
    println!("Available CPUs: {}", sys.cpus().len());

    println!("\n⚙️ Processes:");
    for (pid, process) in sys.processes() {
        println!(
            "[PID: {}] {} ({}%)",
            pid,
            process.name(),
            process.cpu_usage()
        );
    }
}

// ----------------- Disk Usage -----------------
fn run_disk_usage(path: &str) {
    use walkdir::WalkDir;
    use std::fs;

    let mut total_bytes = 0;

    for entry in WalkDir::new(path) {
        let entry = match entry {
            Ok(e) => e,
            Err(_) => continue,
        };

        if entry.file_type().is_file() {
            if let Ok(metadata) = fs::metadata(entry.path()) {
                total_bytes += metadata.len();
            }
        }
    }

    let mb = total_bytes as f64 / (1024.0 * 1024.0);
    println!("📁 Total size of '{}': {:.2} MB", path, mb);
}

// ----------------- Mini Shell -----------------
fn run_shell() {
    println!("🖥️ Mini Shell (type 'exit' to quit)");
    loop {
        print!("$ ");
        io::stdout().flush().unwrap();

        let mut command = String::new();
        if io::stdin().read_line(&mut command).is_err() {
            println!("❌ Failed to read input");
            continue;
        }

        let input = command.trim();
        if input == "exit" {
            break;
        }

        let parts: Vec<&str> = input.split_whitespace().collect();
        if parts.is_empty() {
            continue;
        }

        let output = std::process::Command::new(parts[0])
            .args(&parts[1..])
            .output();

        match output {
            Ok(out) => {
                if !out.stdout.is_empty() {
                    println!("{}", String::from_utf8_lossy(&out.stdout));
                }
                if !out.stderr.is_empty() {
                    eprintln!("{}", String::from_utf8_lossy(&out.stderr));
                }
            }
            Err(e) => println!("❌ Error: {}", e),
        }
    }
}
