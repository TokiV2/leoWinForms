namespace leoWinforms;

public partial class Form1 : Form
{
    private TextBox campoUsuario;
    private TextBox campoSenha;
    private TextBox campoEmail;
    private TextBox campoTelefone;
    public Form1()
    {
        InitializeComponent();
        
        MessageBox.Show("Bem-vindos ao sistema");
        
        this.Text = "System from America";

        campoUsuario = new TextBox();
        campoUsuario.Location = new Point(150, 50);
        campoUsuario.Width = 200;
        Controls.Add(campoUsuario);

        campoEmail = new TextBox();
        campoEmail.Location = new Point(150, 100);
        campoEmail.Width = 200;
        Controls.Add(campoEmail);

        campoSenha = new TextBox();
        campoSenha.Location = new Point(150, 150);
        campoSenha.Width = 200;
        campoSenha.UseSystemPasswordChar = true; 
        Controls.Add(campoSenha);

        campoTelefone = new TextBox();
        campoTelefone.Location = new Point(150, 200);
        campoTelefone.Width = 200;
        campoTelefone.UseSystemPasswordChar = true; 
        Controls.Add(campoTelefone);
    }
    protected override void OnPaint(PaintEventArgs e){
      
    TextRenderer.DrawText(e.Graphics, "USUARIO", Font, new Point(50, 50), Color.Red);

    
    TextRenderer.DrawText(e.Graphics, "SENHA", Font, new Point(50, 100), Color.Red);

    
    TextRenderer.DrawText(e.Graphics, "EMAIL", Font, new Point(50, 150), Color.Red);

    
    TextRenderer.DrawText(e.Graphics, "TELEFONE", Font, new Point(50, 200), Color.Red);

    }
}
