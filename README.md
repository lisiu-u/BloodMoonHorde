package pl.horde;

import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;
import org.bukkit.command.Command;
import org.bukkit.command.CommandSender;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.TabCompleter;
import org.bukkit.entity.Player;

import java.util.List;

public class HordeCommand implements CommandExecutor, TabCompleter {

    private final HordePlugin plugin;

    public HordeCommand(HordePlugin plugin) {
        this.plugin = plugin;
    }

    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
        if (args.length == 0) {
            sender.sendMessage(Component.text("/horde <setbase|info|start|stop|skip|reload>", NamedTextColor.YELLOW));
            return true;
        }

        switch (args[0].toLowerCase()) {
            case "setbase" -> {
                if (!(sender instanceof Player p)) {
                    sender.sendMessage(Component.text("Tylko gracz moze ustawic baze.", NamedTextColor.RED));
                    return true;
                }
                plugin.setBaseLocation(p.getLocation());
                sender.sendMessage(Component.text("✔ Baza ustawiona w miejscu, gdzie stoisz. Hordy beda atakowac ten punkt.", NamedTextColor.GREEN));
            }
            case "info" -> {
                sender.sendMessage(Component.text("─── BloodMoonHorde ───", NamedTextColor.DARK_RED));
                sender.sendMessage(Component.text("Dzien: " + plugin.getCurrentDay(), NamedTextColor.WHITE));
                sender.sendMessage(Component.text("Do hordy: " + plugin.getDaysUntilHorde() + " dni", NamedTextColor.WHITE));
                sender.sendMessage(Component.text("Nastepna horda: #" + plugin.getHordeNumber(), NamedTextColor.WHITE));
                sender.sendMessage(Component.text("Baza: " + (plugin.getBaseLocation() == null ? "NIE USTAWIONA (/horde setbase)"
                        : format(plugin.getBaseLocation())), plugin.getBaseLocation() == null ? NamedTextColor.RED : NamedTextColor.WHITE));
                if (plugin.getHordeManager().isHordeActive()) {
                    sender.sendMessage(Component.text("HORDA AKTYWNA! Pozostalo mobow: "
                            + plugin.getHordeManager().getRemainingCount(), NamedTextColor.RED));
                }
            }
            case "start" -> {
                if (plugin.getHordeManager().isHordeActive()) {
                    sender.sendMessage(Component.text("Horda juz trwa!", NamedTextColor.RED));
                } else {
                    int num = args.length > 1 ? parseInt(args[1], plugin.getHordeNumber()) : plugin.getHordeNumber();
                    plugin.getHordeManager().startHorde(num);
                    sender.sendMessage(Component.text("Wystartowano horde #" + num + " (test).", NamedTextColor.GREEN));
                }
            }
            case "stop" -> {
                plugin.getHordeManager().stopHorde(true);
                sender.sendMessage(Component.text("Horda zatrzymana i moby usuniete.", NamedTextColor.GREEN));
            }
            case "reload" -> {
                plugin.reloadConfig();
                sender.sendMessage(Component.text("Config przeladowany.", NamedTextColor.GREEN));
            }
            default -> sender.sendMessage(Component.text("Nieznana podkomenda.", NamedTextColor.RED));
        }
        return true;
    }

    private String format(org.bukkit.Location l) {
        return l.getWorld().getName() + " " + l.getBlockX() + ", " + l.getBlockY() + ", " + l.getBlockZ();
    }

    private int parseInt(String s, int def) {
        try { return Math.max(1, Integer.parseInt(s)); } catch (NumberFormatException e) { return def; }
    }

    @Override
    public List<String> onTabComplete(CommandSender sender, Command command, String label, String[] args) {
        if (args.length == 1) {
            return List.of("setbase", "info", "start", "stop", "reload").stream()
                    .filter(s -> s.startsWith(args[0].toLowerCase())).toList();
        }
        return List.of();
    }
}
