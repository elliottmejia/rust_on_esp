FROM debian:bookworm-slim

RUN apt-get update && apt-get install -y \
    curl \
    build-essential \
    pkg-config \
    libssl-dev \
    libusb-1.0-0-dev \
    libudev-dev \
    git \
    python3 \
    python3-pip \
    cmake \
    zsh \
    neovim \
    unzip \
    ripgrep \
    fd-find \
    nodejs \
    npm \
    && rm -rf /var/lib/apt/lists/*

# Install rustup and Rust toolchain
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
ENV PATH="/root/.cargo/bin:${PATH}"

# Install stable toolchain with rust-src and RISC-V targets
RUN rustup toolchain install stable --component rust-src
RUN rustup target add riscv32imc-unknown-none-elf
RUN rustup target add riscv32imac-unknown-none-elf

# Install espup and set up Xtensa toolchain
RUN cargo install espup --locked
RUN espup install
RUN echo '. $HOME/export-esp.sh' >> $HOME/.bashrc

# Install esp-generate
RUN cargo install esp-generate --locked

# Install espflash
RUN cargo install espflash --locked

# Install probe-rs
RUN curl --proto '=https' --tlsv1.2 -LsSf https://github.com/probe-rs/probe-rs/releases/latest/download/probe-rs-tools-installer.sh | sh

# Install esp-config with TUI
RUN cargo install esp-config --features=tui --locked

# Set up zsh with Oh My Zsh and plugins
RUN sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended
RUN git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-/root/.oh-my-zsh/custom}/plugins/zsh-autosuggestions && \
    git clone https://github.com/zsh-users/zsh-syntax-highlighting ${ZSH_CUSTOM:-/root/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting && \
    git clone https://github.com/zsh-users/zsh-completions ${ZSH_CUSTOM:-/root/.oh-my-zsh/custom}/plugins/zsh-completions
RUN sed -i 's/plugins=(git)/plugins=(git gitfast git-extras zsh-autosuggestions zsh-syntax-highlighting zsh-completions)/' /root/.zshrc
RUN echo '. $HOME/export-esp.sh' >> /root/.zshrc

# Install Claude Code
RUN npm install -g @anthropic-ai/claude-code

# Install Neovim plugin manager (lazy.nvim) and kickstart config
RUN git clone https://github.com/nvim-lua/kickstart.nvim.git /root/.config/nvim

SHELL ["/bin/zsh", "-c"]
ENV SHELL=/bin/zsh
