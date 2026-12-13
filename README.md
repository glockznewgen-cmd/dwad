
#!/usr/bin/env bash
# Zaystrap Intel installer for macOS 10.13+ (including 10.15.7 Catalina).
# On the Mac:
#   curl -fsSL "<raw-url-to-this-file>" | bash
set -euo pipefail
IFS=$'\n\t'

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
CYAN='\033[0;36m'
BOLD='\033[1m'
NC='\033[0m'

CHECK="${GREEN}✔${NC}"
CROSS="${RED}✖${NC}"
INFO="${CYAN}➜${NC}"
WARN="${YELLOW}⚠${NC}"

DMG_URL="https://github.com/AppleBlox/appleblox/releases/download/0.9.0/AppleBlox-0.9.0_x64.dmg"
APP_NAME="Zaystrap"

section() {
	echo
	echo -e "${BOLD}${CYAN}==> $1${NC}"
}

run_step() {
	local msg="$1"
	shift
	echo -ne "${CYAN}[...]${NC} $msg\r"
	if "$@" >/dev/null 2>&1; then
		printf "\r\033[K${GREEN}${CHECK} %s${NC}\n" "$msg"
	else
		printf "\r\033[K${RED}${CROSS} %s${NC}\n" "$msg"
		exit 1
	fi
}

banner() {
	clear
	echo -e "${BOLD}${CYAN}"
	cat <<'EOF'
 ________   ______   __    __   ______  ________  _______    ______   _______
|        \ /      \ |  \  |  \ /      \|        \|       \  /      \ |       \
 \$$$$$$$$|  $$$$$$\| $$  | $$|  $$$$$$\\$$$$$$$$| $$$$$$$\|  $$$$$$\| $$$$$$$\
    /  $$ | $$__| $$| $$  | $$| $$___\$$  | $$   | $$__| $$| $$__| $$| $$__/ $$
   /  $$  | $$    $$| $$  | $$ \$$    \   | $$   | $$    $$| $$    $$| $$    $$
  /  $$   | $$$$$$$$| $$  | $$ _\$$$$$$\  | $$   | $$$$$$$\| $$$$$$$$| $$$$$$$
 /  $$___ | $$  | $$| $$__/ $$|  \__| $$  | $$   | $$  | $$| $$  | $$| $$
|  $$    \| $$  | $$ \$$    $$ \$$    $$  | $$   | $$  | $$| $$  | $$| $$
 \$$$$$$$$ \$$   \$$  \$$$$$$   \$$$$$$    \$$    \$$   \$$ \$$   \$$ \$$
EOF
	echo -e "${NC}"
	echo -e "${BLUE}=[ Zaystrap (Intel) Installer ]=${NC}"
	echo -e "${CYAN}macOS 10.13+ · Catalina 10.15.7 supported${NC}"
	echo
}

die() {
	echo -e "${RED}${CROSS} $1${NC}" >&2
	exit 1
}

rebrand_app() {
	local app="$1"
	local plist="$app/Contents/Info.plist"
	[ -f "$plist" ] || return 0
	/usr/libexec/PlistBuddy -c "Set :CFBundleName ${APP_NAME}" "$plist" 2>/dev/null || true
	/usr/libexec/PlistBuddy -c "Set :CFBundleDisplayName ${APP_NAME}" "$plist" 2>/dev/null || \
		/usr/libexec/PlistBuddy -c "Add :CFBundleDisplayName string ${APP_NAME}" "$plist" 2>/dev/null || true
}

mount_dmg() {
	local dmg="$1"
	hdiutil attach -nobrowse -readonly -mountrandom /tmp "$dmg" 2>/dev/null | awk -F'\t' '/\/(Volumes|private\/tmp|tmp)\// {print $NF; exit}'
}

extract_app() {
	local mount="$1"
	local out_dir="$2"
	local pkg app_src expanded

	app_src="$(find "$mount" -maxdepth 2 -name '*.app' -type d | head -n 1 || true)"
	if [ -n "$app_src" ]; then
		cp -R "$app_src" "$out_dir/${APP_NAME}.app"
		return 0
	fi

	pkg="$(find "$mount" -maxdepth 2 -name '*.pkg' | head -n 1 || true)"
	[ -n "$pkg" ] || return 1

	expanded="$TEMP/pkg"
	cp "$pkg" "$TEMP/install.pkg"
	pkgutil --expand-full "$TEMP/install.pkg" "$expanded"
	app_src="$(find "$expanded" -name '*.app' -type d | head -n 1 || true)"
	[ -n "$app_src" ] || return 1
	cp -R "$app_src" "$out_dir/${APP_NAME}.app"
}

main() {
	banner

	[ "$(uname -s)" = "Darwin" ] || die "This installer only runs on macOS."

	if [ "$(uname -m)" != "x86_64" ]; then
		echo -e "${WARN} This Mac is not Intel. The Catalina Intel build will run under Rosetta if available."
	fi

	if [ -w "/Applications" ]; then
		APP_DIR="/Applications"
		echo -e "${INFO} Installing to /Applications"
	else
		APP_DIR="$HOME/Applications"
		mkdir -p "$APP_DIR"
		echo -e "${WARN} Using $APP_DIR (no write access to /Applications)"
	fi

	TEMP="$(mktemp -d)"
	trap 'hdiutil detach "$MOUNT" >/dev/null 2>&1 || true; rm -rf "$TEMP"' EXIT

	section "Preparing"
	run_step "Closing old launcher windows" bash -c 'killall -9 Zaystrap AppleBlox bootstrap 2>/dev/null || true'

	if [ -e "$APP_DIR/${APP_NAME}.app" ]; then
		run_step "Removing old ${APP_NAME}.app" rm -rf "$APP_DIR/${APP_NAME}.app"
	fi

	section "Downloading"
	echo -e "${INFO} Fetching Intel disk image (~26 MB)"
	curl -fL --progress-bar "$DMG_URL" -o "$TEMP/zaystrap.dmg" || die "Download failed."
	run_step "Downloaded disk image" true
	MOUNT="$(mount_dmg "$TEMP/zaystrap.dmg")"
	[ -n "${MOUNT:-}" ] || die "Could not mount the disk image."
	run_step "Mounted disk image" true

	section "Installing ${APP_NAME}"
	run_step "Extracting app" extract_app "$MOUNT" "$TEMP"
	[ -d "$TEMP/${APP_NAME}.app" ] || die "The disk image did not contain an app."

	rebrand_app "$TEMP/${APP_NAME}.app"

	if cp -R "$TEMP/${APP_NAME}.app" "$APP_DIR/${APP_NAME}.app" 2>/dev/null; then
		run_step "Copied to $APP_DIR" true
	else
		echo -e "${WARN} Need administrator permission to install to $APP_DIR"
		sudo cp -R "$TEMP/${APP_NAME}.app" "$APP_DIR/${APP_NAME}.app"
		run_step "Copied to $APP_DIR" true
	fi

	run_step "Clearing quarantine" xattr -cr "$APP_DIR/${APP_NAME}.app"

	hdiutil detach "$MOUNT" >/dev/null 2>&1 || true
	MOUNT=""

	echo
	echo -e "${GREEN}${BOLD}Installation complete.${NC}"
	echo -e "${INFO} App: ${BOLD}$APP_DIR/${APP_NAME}.app${NC}"
	echo -e "${INFO} On macOS 10.15.7, choose ${BOLD}Open in default browser${NC} if asked."
	echo

	open "$APP_DIR/${APP_NAME}.app" || true
}

main "$@"
