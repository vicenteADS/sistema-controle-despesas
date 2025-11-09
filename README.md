# sistema-controle-despesasimport java.io.*;
import java.nio.file.*;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.*;

/*
 Single-file Java implementation of "Sistema de Controle de Despesas"
 - Stores data in text files under ./data
 - Demonstrates: abstract classes, inheritance, interfaces, polymorphism,
   overloaded constructors, static attributes, password hashing (SHA-256),
   and basic CRUD for expenses, types and users.

 How to compile:
 javac SistemaControleDespesas.java
 java SistemaControleDespesas

*/

public class SistemaControleDespesas {
    public static final Scanner SCANNER = new Scanner(System.in);
    public static final DateTimeFormatter DF = DateTimeFormatter.ofPattern("dd/MM/yyyy");

    // data folder and files
    public static final Path DATA_DIR = Paths.get("data");
    public static final Path DESPESAS_FILE = DATA_DIR.resolve("despesas.txt");
    public static final Path TIPOS_FILE = DATA_DIR.resolve("tipos_despesa.txt");
    public static final Path USUARIOS_FILE = DATA_DIR.resolve("usuarios.txt");

    public static void main(String[] args) throws Exception {
        ensureDataFiles();
        System.out.println("=== SISTEMA DE CONTROLE DE DESPESAS (Java) ===");
        while (true) {
            System.out.println();
            System.out.println("Menu Principal");
            System.out.println("1. Entrar Despesa");
            System.out.println("2. Anotar Pagamento");
            System.out.println("3. Listar Despesas em Aberto no período");
            System.out.println("4. Listar Despesas Pagas no período");
            System.out.println("5. Gerenciar Tipos de Despesa");
            System.out.println("6. Gerenciar Usuários");
            System.out.println("7. Sair");
            System.out.print("Escolha: ");
            String op = SCANNER.nextLine().trim();
            switch (op) {
                case "1": entrarDespesa(); break;
                case "2": anotarPagamento(); break;
                case "3": listarDespesas(false); break;
                case "4": listarDespesas(true); break;
                case "5": gerenciarTipos(); break;
                case "6": gerenciarUsuarios(); break;
                case "7": System.out.println("Saindo..."); return;
                default: System.out.println("Opção inválida.");
            }
        }
    }

    // Ensure data folder and files exist
    private static void ensureDataFiles() throws IOException {
        if (!Files.exists(DATA_DIR)) Files.createDirectories(DATA_DIR);
        if (!Files.exists(DESPESAS_FILE)) Files.createFile(DESPESAS_FILE);
        if (!Files.exists(TIPOS_FILE)) Files.createFile(TIPOS_FILE);
        if (!Files.exists(USUARIOS_FILE)) Files.createFile(USUARIOS_FILE);
    }

    // ---------- MENU ACTIONS ----------
    private static void entrarDespesa() throws IOException {
        System.out.println("--- Entrar Despesa ---");
        System.out.print("Descrição: ");
        String desc = SCANNER.nextLine().trim();
        System.out.print("Valor (ex: 123.45): ");
        double valor = Double.parseDouble(SCANNER.nextLine().trim());
        System.out.print("Data de vencimento (dd/MM/yyyy): ");
        LocalDate venc = LocalDate.parse(SCANNER.nextLine().trim(), DF);
        System.out.println("Tipos disponíveis:");
        List<String> tipos = TipoDespesa.listaTipos();
        for (int i=0;i<tipos.size();i++) System.out.println((i+1)+". "+tipos.get(i));
        System.out.print("Escolha tipo (número ou nome). Para criar novo, deixe em branco: ");
        String tipoEscolha = SCANNER.nextLine().trim();
        String tipo = "GERAL";
        if (tipoEscolha.isEmpty()) {
            System.out.print("Nome do novo tipo: ");
            tipo = SCANNER.nextLine().trim();
            TipoDespesa.criarTipo(tipo);
        } else {
            try {
                int idx = Integer.parseInt(tipoEscolha)-1;
                tipo = tipos.get(idx);
            } catch (Exception e) {
                tipo = tipoEscolha;
            }
        }

        System.out.print("Categoria (Transporte/Eventual/Superfluo/Outro): ");
        String cat = SCANNER.nextLine().trim();

        Despesa d;
        // Demonstrate overloaded constructors and subclasses
        switch (cat.toLowerCase()) {
            case "transporte": d = new Transporte(desc, valor, venc, tipo); break;
            case "eventual": d = new Eventual(desc, valor, venc, tipo); break;
            case "superfluo": d = new Superfluo(desc, valor, venc, tipo); break;
            default: d = new DespesaSimples(desc, valor, venc, tipo); break;
        }
        d.salvar();
        System.out.println("Despesa salva com id="+d.getId());
    }

    private static void anotarPagamento() throws IOException {
        System.out.println("--- Anotar Pagamento ---");
        List<Despesa> pendentes = Despesa.carregarTodas(false);
        if (pendentes.isEmpty()) { System.out.println("Nenhuma despesa pendente."); return; }
        for (Despesa d: pendentes) System.out.println(d.brief());
        System.out.print("Digite o ID da despesa a pagar: ");
        long id = Long.parseLong(SCANNER.nextLine().trim());
        Despesa alvo = Despesa.buscarPorId(id);
        if (alvo==null) { System.out.println("Despesa não encontrada."); return; }
        System.out.print("Valor pago: ");
        double v = Double.parseDouble(SCANNER.nextLine().trim());
        System.out.print("Data do pagamento (dd/MM/yyyy): ");
        LocalDate dp = LocalDate.parse(SCANNER.nextLine().trim(), DF);
        alvo.pagar(dp, v);
        Despesa.atualizarArquivo(alvo);
        System.out.println("Pagamento registrado.");
    }

    private static void listarDespesas(boolean apenasPagas) throws IOException {
        System.out.println(apenasPagas?"--- Despesas Pagas ---":"--- Despesas em Aberto ---");
        System.out.print("Data inicial (dd/MM/yyyy): ");
        LocalDate d1 = LocalDate.parse(SCANNER.nextLine().trim(), DF);
        System.out.print("Data final (dd/MM/yyyy): ");
        LocalDate d2 = LocalDate.parse(SCANNER.nextLine().trim(), DF);
        List<Despesa> todas = Despesa.carregarTodas(true);
        List<Despesa> filtro = new ArrayList<>();
        for (Despesa d: todas) {
            if (apenasPagas == d.isPaga()) {
                LocalDate dataRef = d.isPaga()? d.getDataPagamento() : d.getVencimento();
                if ((dataRef.isEqual(d1) || dataRef.isAfter(d1)) && (dataRef.isEqual(d2) || dataRef.isBefore(d2))) {
                    filtro.add(d);
                }
            }
        }
        if (filtro.isEmpty()) System.out.println("Nenhuma despesa encontrada no período.");
        else {
            for (Despesa d: filtro) System.out.println(d.full());
            // submenu
            while (true) {
                System.out.println("--- Submenu ---");
                System.out.println("1. Editar Despesa");
                System.out.println("2. Excluir Despesa");
                System.out.println("3. Voltar ao Menu Principal");
                System.out.print("Escolha: ");
                String op = SCANNER.nextLine().trim();
                if (op.equals("1")) { editarDespesa(); break; }
                else if (op.equals("2")) { excluirDespesa(); break; }
                else if (op.equals("3")) break;
                else System.out.println("Opção inválida.");
            }
        }
    }

    private static void editarDespesa() throws IOException {
        System.out.print("ID da despesa a editar: ");
        long id = Long.parseLong(SCANNER.nextLine().trim());
        Despesa d = Despesa.buscarPorId(id);
        if (d==null) { System.out.println("Despesa não encontrada."); return; }
        System.out.println("Deixe em branco para manter o valor atual.");
        System.out.print("Nova descrição ["+d.getDescricao()+"]: ");
        String nd = SCANNER.nextLine().trim(); if (!nd.isEmpty()) d.setDescricao(nd);
        System.out.print("Novo valor ["+d.getValor()+"]: ");
        String nv = SCANNER.nextLine().trim(); if (!nv.isEmpty()) d.setValor(Double.parseDouble(nv));
        System.out.print("Novo vencimento ["+d.getVencimento().format(DF)+"]: ");
        String nvenc = SCANNER.nextLine().trim(); if (!nvenc.isEmpty()) d.setVencimento(LocalDate.parse(nvenc, DF));
        Despesa.atualizarArquivo(d);
        System.out.println("Despesa atualizada.");
    }

    private static void excluirDespesa() throws IOException {
        System.out.print("ID da despesa a excluir: ");
        long id = Long.parseLong(SCANNER.nextLine().trim());
        List<String> linhas = Files.readAllLines(DESPESAS_FILE);
        List<String> out = new ArrayList<>();
        boolean removed = false;
        for (String l: linhas) {
            if (l.trim().isEmpty()) continue;
            String[] f = l.split(";", -1);
            if (Long.parseLong(f[0])==id) { removed = true; continue; }
            out.add(l);
        }
        if (removed) Files.write(DESPESAS_FILE, out);
        System.out.println(removed?"Despesa excluída.":"ID não encontrado.");
    }

    // ---------- TIPOS ----------
    private static void gerenciarTipos() throws IOException {
        while (true) {
            System.out.println("--- Gerenciar Tipos de Despesa ---");
            System.out.println("1. Listar Tipos");
            System.out.println("2. Criar Tipo");
            System.out.println("3. Editar Tipo");
            System.out.println("4. Excluir Tipo");
            System.out.println("5. Voltar");
            System.out.print("Escolha: ");
            String op = SCANNER.nextLine().trim();
            switch (op) {
                case "1": TipoDespesa.listar(); break;
                case "2": System.out.print("Nome do novo tipo: "); TipoDespesa.criarTipo(SCANNER.nextLine().trim()); break;
                case "3": System.out.print("Nome do tipo atual: "); TipoDespesa.editarTipo(SCANNER.nextLine().trim()); break;
                case "4": System.out.print("Nome do tipo a excluir: "); TipoDespesa.excluirTipo(SCANNER.nextLine().trim()); break;
                case "5": return;
                default: System.out.println("Inválido.");
            }
        }
    }

    // ---------- USUÁRIOS ----------
    private static void gerenciarUsuarios() throws IOException {
        while (true) {
            System.out.println("--- Gerenciar Usuários ---");
            System.out.println("1. Listar");
            System.out.println("2. Criar");
            System.out.println("3. Editar (senha)");
            System.out.println("4. Voltar");
            System.out.print("Escolha: ");
            String op = SCANNER.nextLine().trim();
            switch (op) {
                case "1": Usuario.listar(); break;
                case "2":
                    System.out.print("Login: "); String login = SCANNER.nextLine().trim();
                    System.out.print("Senha: "); String senha = SCANNER.nextLine().trim();
                    Usuario.criarUsuario(login, senha); break;
                case "3":
                    System.out.print("Login: "); String l = SCANNER.nextLine().trim();
                    System.out.print("Nova senha: "); String s = SCANNER.nextLine().trim();
                    Usuario.alterarSenha(l, s); break;
                case "4": return;
                default: System.out.println("Inválido.");
            }
        }
    }
}

// ---------- Interfaces and Classes ----------
interface Pagavel {
    void pagar(LocalDate data, double valor);
}

abstract class Despesa implements Pagavel {
    private static long contador = carregarUltimoId();

    protected long id;
    protected String descricao;
    protected double valor;
    protected LocalDate vencimento;
    protected String tipo;
    protected boolean paga = false;
    protected LocalDate dataPagamento = null;
    protected double valorPago = 0.0;

    // Overloaded constructors
    public Despesa(String descricao, double valor, LocalDate vencimento, String tipo) {
        this.id = ++contador;
        this.descricao = descricao;
        this.valor = valor;
        this.vencimento = vencimento;
        this.tipo = tipo;
    }

    public Despesa(long id, String descricao, double valor, LocalDate vencimento, String tipo, boolean paga, LocalDate dp, double vp) {
        this.id = id; this.descricao = descricao; this.valor = valor; this.vencimento = vencimento; this.tipo = tipo; this.paga = paga; this.dataPagamento = dp; this.valorPago = vp;
        if (id>contador) contador = id;
    }

    public long getId(){return id;}
    public String getDescricao(){return descricao;}
    public void setDescricao(String d){this.descricao=d;}
    public double getValor(){return valor;}
    public void setValor(double v){this.valor=v;}
    public LocalDate getVencimento(){return vencimento;}
    public void setVencimento(LocalDate v){this.vencimento=v;}
    public boolean isPaga(){return paga;}
    public LocalDate getDataPagamento(){return dataPagamento;}
    public double getValorPago(){return valorPago;}

    public String brief(){
        return String.format("ID:%d | %s | R$ %.2f | Venc: %s | Tipo: %s | Paga:%b", id, descricao, valor, vencimento.format(SistemaControleDespesas.DF), tipo, paga);
    }
    public String full(){
        return brief() + (paga? String.format(" | Pago em %s por R$ %.2f", dataPagamento.format(SistemaControleDespesas.DF), valorPago): "");
    }

    public void salvar() throws IOException {
        String linha = toLinha();
        Files.write(SistemaControleDespesas.DESPESAS_FILE, Collections.singleton(linha), StandardOpenOption.APPEND);
    }

    public static void atualizarArquivo(Despesa d) throws IOException {
        List<String> linhas = Files.readAllLines(SistemaControleDespesas.DESPESAS_FILE);
        List<String> out = new ArrayList<>();
        boolean found=false;
        for (String l: linhas) {
            if (l.trim().isEmpty()) continue;
            String[] f = l.split(";", -1);
            long id = Long.parseLong(f[0]);
            if (id==d.id) { out.add(d.toLinha()); found=true; }
            else out.add(l);
        }
        if (!found) out.add(d.toLinha());
        Files.write(SistemaControleDespesas.DESPESAS_FILE, out);
    }

    public static Despesa buscarPorId(long id) throws IOException {
        List<Despesa> todas = carregarTodas(true);
        for (Despesa d: todas) if (d.id==id) return d;
        return null;
    }

    public static List<Despesa> carregarTodas(boolean incluirPagasETodas) throws IOException {
        List<String> linhas = Files.readAllLines(SistemaControleDespesas.DESPESAS_FILE);
        List<Despesa> lista = new ArrayList<>();
        for (String l: linhas) {
            if (l.trim().isEmpty()) continue;
            // formato: id;classe;descricao;valor;venc;tipo;paga;dataPag;valorPago
            String[] f = l.split(";", -1);
            long id = Long.parseLong(f[0]);
            String classe = f[1];
            String desc = f[2];
            double val = Double.parseDouble(f[3]);
            LocalDate venc = LocalDate.parse(f[4], SistemaControleDespesas.DF);
            String tipo = f[5];
            boolean paga = Boolean.parseBoolean(f[6]);
            LocalDate dp = f[7].isEmpty()? null : LocalDate.parse(f[7], SistemaControleDespesas.DF);
            double vp = f[8].isEmpty()? 0.0 : Double.parseDouble(f[8]);
            Despesa d;
            switch (classe) {
                case "Transporte": d = new Transporte(id, desc, val, venc, tipo, paga, dp, vp); break;
                case "Eventual": d = new Eventual(id, desc, val, venc, tipo, paga, dp, vp); break;
                case "Superfluo": d = new Superfluo(id, desc, val, venc, tipo, paga, dp, vp); break;
                default: d = new DespesaSimples(id, desc, val, venc, tipo, paga, dp, vp); break;
            }
            lista.add(d);
        }
        return lista;
    }

    protected String toLinha() {
        // id;classe;descricao;valor;venc;tipo;paga;dataPag;valorPago
        return String.join(";",
                String.valueOf(id), this.getClass().getSimpleName(), descricao.replace(";",","), String.format(Locale.US, "%.2f", valor), vencimento.format(SistemaControleDespesas.DF), tipo.replace(";",","), String.valueOf(paga), (dataPagamento==null? "": dataPagamento.format(SistemaControleDespesas.DF)), (valorPago==0.0? "": String.format(Locale.US, "%.2f", valorPago))
        );
    }

    @Override
    public void pagar(LocalDate data, double valor) {
        this.paga = true;
        this.dataPagamento = data;
        this.valorPago = valor;
    }

    private static long carregarUltimoId() {
        try {
            if (!Files.exists(SistemaControleDespesas.DESPESAS_FILE)) return 0;
            List<String> l = Files.readAllLines(SistemaControleDespesas.DESPESAS_FILE);
            long max=0;
            for (String s: l) if (!s.trim().isEmpty()) {
                String[] f = s.split(";", -1);
                long id = Long.parseLong(f[0]); if (id>max) max=id;
            }
            return max;
        } catch (Exception e) { return 0; }
    }
}

// Concrete subclasses (override if need custom behavior)
class Transporte extends Despesa {
    public Transporte(String descricao, double valor, LocalDate vencimento, String tipo) { super(descricao, valor, vencimento, tipo); }
    public Transporte(long id, String descricao, double valor, LocalDate vencimento, String tipo, boolean paga, LocalDate dp, double vp) { super(id, descricao, valor, vencimento, tipo, paga, dp, vp); }
}
class Eventual extends Despesa {
    public Eventual(String descricao, double valor, LocalDate vencimento, String tipo) { super(descricao, valor, vencimento, tipo); }
    public Eventual(long id, String descricao, double valor, LocalDate vencimento, String tipo, boolean paga, LocalDate dp, double vp) { super(id, descricao, valor, vencimento, tipo, paga, dp, vp); }
}
class Superfluo extends Despesa {
    public Superfluo(String descricao, double valor, LocalDate vencimento, String tipo) { super(descricao, valor, vencimento, tipo); }
    public Superfluo(long id, String descricao, double valor, LocalDate vencimento, String tipo, boolean paga, LocalDate dp, double vp) { super(id, descricao, valor, vencimento, tipo, paga, dp, vp); }
}
class DespesaSimples extends Despesa {
    public DespesaSimples(String descricao, double valor, LocalDate vencimento, String tipo) { super(descricao, valor, vencimento, tipo); }
    public DespesaSimples(long id, String descricao, double valor, LocalDate vencimento, String tipo, boolean paga, LocalDate dp, double vp) { super(id, descricao, valor, vencimento, tipo, paga, dp, vp); }
}

// ---------- TipoDespesa ----------
class TipoDespesa {
    public static List<String> listaTipos() throws IOException {
        List<String> linhas = Files.readAllLines(SistemaControleDespesas.TIPOS_FILE);
        List<String> out = new ArrayList<>();
        for (String l: linhas) if (!l.trim().isEmpty()) out.add(l.trim());
        if (out.isEmpty()) { out.add("GERAL"); Files.write(SistemaControleDespesas.TIPOS_FILE, Arrays.asList("GERAL")); }
        return out;
    }
    public static void listar() throws IOException { List<String> t = listaTipos(); for (String s: t) System.out.println("- "+s); }
    public static void criarTipo(String nome) throws IOException {
        if (nome==null || nome.trim().isEmpty()) { System.out.println("Nome inválido."); return; }
        List<String> t = listaTipos(); if (t.contains(nome)) { System.out.println("Tipo já existe."); return; }
        Files.write(SistemaControleDespesas.TIPOS_FILE, Collections.singleton(nome), StandardOpenOption.APPEND);
        System.out.println("Tipo criado: "+nome);
    }
    public static void editarTipo(String atual) throws IOException {
        List<String> t = listaTipos(); if (!t.contains(atual)) { System.out.println("Tipo não existe."); return; }
        System.out.print("Novo nome: "); String novo = SistemaControleDespesas.SCANNER.nextLine().trim();
        List<String> out = new ArrayList<>();
        for (String s: t) out.add(s.equals(atual)? novo: s);
        Files.write(SistemaControleDespesas.TIPOS_FILE, out);
        System.out.println("Tipo alterado.");
    }
    public static void excluirTipo(String nome) throws IOException {
        List<String> t = listaTipos(); if (!t.contains(nome)) { System.out.println("Tipo não existe."); return; }
        List<String> out = new ArrayList<>(); for (String s: t) if (!s.equals(nome)) out.add(s);
        Files.write(SistemaControleDespesas.TIPOS_FILE, out);
        System.out.println("Tipo excluído.");
    }
}

// ---------- Usuario ----------
class Usuario {
    private String login;
    private String senhaHash;

    public Usuario(String login, String senhaHash) { this.login = login; this.senhaHash = senhaHash; }
    public String getLogin(){return login;}

    public static void criarUsuario(String login, String senha) throws IOException {
        if (login.isEmpty() || senha.isEmpty()) { System.out.println("Login/senha inválidos."); return; }
        Map<String,String> m = carregarUsuarios();
        if (m.containsKey(login)) { System.out.println("Usuário já existe."); return; }
        String hash = hashSenha(senha);
        Files.write(SistemaControleDespesas.USUARIOS_FILE, Collections.singleton(login+";"+hash), StandardOpenOption.APPEND);
        System.out.println("Usuário criado: "+login);
    }

    public static void listar() throws IOException {
        Map<String,String> m = carregarUsuarios();
        if (m.isEmpty()) { System.out.println("Nenhum usuário cadastrado."); return; }
        for (String l: m.keySet()) System.out.println("- "+l);
    }

    public static void alterarSenha(String login, String nova) throws IOException {
        Map<String,String> m = carregarUsuarios();
        if (!m.containsKey(login)) { System.out.println("Usuário não existe."); return; }
        m.put(login, hashSenha(nova));
        List<String> out = new ArrayList<>();
        for (Map.Entry<String,String> e: m.entrySet()) out.add(e.getKey()+";"+e.getValue());
        Files.write(SistemaControleDespesas.USUARIOS_FILE, out);
        System.out.println("Senha atualizada.");
    }

    private static Map<String,String> carregarUsuarios() throws IOException {
        Map<String,String> m = new LinkedHashMap<>();
        List<String> linhas = Files.readAllLines(SistemaControleDespesas.USUARIOS_FILE);
        for (String l: linhas) if (!l.trim().isEmpty()) {
            String[] f = l.split(";", -1);
            if (f.length>=2) m.put(f[0], f[1]);
        }
        return m;
    }

    // SHA-256 hashing
    public static String hashSenha(String senha) {
        try {
            MessageDigest md = MessageDigest.getInstance("SHA-256");
            byte[] digest = md.digest(senha.getBytes());
            StringBuilder sb = new StringBuilder();
            for (byte b: digest) sb.append(String.format("%02x", b));
            return sb.toString();
        } catch (NoSuchAlgorithmException e) { throw new RuntimeException(e); }
    }
}
